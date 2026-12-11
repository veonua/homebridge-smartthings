# SmartThings Local for Homebridge

Connect SmartThings devices to Apple Home through Homebridge. Add credentials for a compatible SmartThings hub to read device state, send commands, and receive events over your local network. You can also publish supported devices to Google Home over Matter.

## Install the beta

Use Node.js 22, 24, or 26 and Homebridge 1.6 or later. Matter requires Homebridge 2.1 or later.

```sh
npm install -g homebridge-smartthings-local@beta
```

Open **SmartThings Local** in Homebridge UI, enter a SmartThings API access token, and restart Homebridge. Start with [cloud setup](#cloud-setup), then add [local hub access](#local-hub-access) or [Matter](#google-home-over-matter) as needed.

## Cloud setup

1. Create a SmartThings personal access token with device read (`r:devices`) and execute (`x:devices`) permissions. Include location read (`r:locations`) if you use `IgnoreLocations`. [Create a token](https://account.smartthings.com/tokens)
2. Enter the token in **Access Token** in Homebridge UI. For manual configuration, add this object to the `platforms` array in `config.json`.

   ```json
   {
     "platform": "HomeBridgeSmartThings",
     "name": "SmartThings Local",
     "BaseURL": "https://api.smartthings.com/v1/",
     "AccessToken": "YOUR_SMARTTHINGS_ACCESS_TOKEN"
   }
   ```

3. Restart Homebridge. Use `IgnoreDevices` for device names and `IgnoreLocations` for location names as shown in the SmartThings app. Changes to these lists take effect after restart.

New SmartThings personal access tokens expire after 24 hours. Replace the token in Homebridge when it expires. Automatic renewal described below applies to the separate local hub token. [SmartThings token documentation](https://developer.smartthings.com/docs/getting-started/authorization-and-permissions)

## Local hub access

Local access requires a provisioned hub credentials file and a working cloud `AccessToken`. Initial Samsung Account sign-in and hub credential provisioning happen separately from this beta. The hub file must contain `hubId`, `hubHost`, `access_token`, and `public_certificate`. Use the absolute path on the Homebridge host and restrict access to the Homebridge user.

| Setting | When to use it |
| --- | --- |
| `LocalHubTokenFile` | Supply the path to your existing hub credentials file. |
| `LocalHubEvents` | Receive local device state, availability, and discovery events once local access is working. |
| `LocalHubAutoRenew` | Renew the hub token when a Samsung Account credential file is in place. See [token renewal](#local-hub-token-renewal). |
| `RefreshDeviceMetadataOnStart` | Refresh cached device profiles after changing an Edge driver or device profile. Turn it off after a successful refresh. |
| `SetColorDevices` | List light names or IDs that need a combined `setColor` command for hue and saturation. |

Homebridge caches device metadata and uses the cloud catalog when the cache is missing or a new local device needs metadata. The plugin can fall back to the cloud for status and health reads. It sends commands for devices listed by the local hub to that hub. A failed or uncertain local command is reported without replaying it through the cloud.

When local events are enabled, a reconnect refreshes state and availability. Join events and events from unknown devices trigger discovery, with retries if metadata is delayed. Supported devices can appear in Homebridge and Matter without restarting. Momentary events such as button presses can be missed during a disconnect.

### Local hub token renewal

Place `samsung-account-token.json` beside the hub credentials file and enable `LocalHubAutoRenew`. The Homebridge user must own the directory (`0700`) and both files (`0600`). The Samsung file holds the existing Samsung Account access and refresh tokens and their expiry times. Renewal checks run at startup and periodically. The worker renews the hub token when six hours or less remain and requires internet access and a successful local hub check. It uses `/usr/bin/flock` on Linux or `/usr/bin/lockf` on macOS.

Use a single host to renew each Samsung Account credential. Samsung can rotate the refresh token. Keep the latest credential file and avoid restoring an older copy over it. If the plugin reports `RefreshOutcomeUnknown`, confirm which credential is current or sign in again before resuming renewal.

### Apple Adaptive Lighting

Enable `LocalHubTokenFile` and `LocalHubEvents` for lights with brightness and color-temperature controls. Select Adaptive Lighting for each eligible light in Apple Home and turn off SmartThings Circadian mode for those lights to avoid competing schedules. Adaptive Lighting sends temperature changes through the local hub and needs a Home hub to renew its schedule.

## Google Home over Matter

1. On Homebridge 2.1 or later, enable Matter on the bridge or child bridge that runs SmartThings Local.
2. Turn on **Publish SmartThings Devices over Matter** (`"Matter": true`) in the plugin settings and restart Homebridge.
3. Scan the bridge's **Matter** QR code in Google Home. An existing Matter pairing can discover the newly published devices. Apple Home remains available on bridges with HomeKit Accessory Protocol (HAP) enabled.

The Matter bridge supports switches, outlets, dimmable and color-capable lights, and motion, contact, leak, temperature, humidity, light, and air-quality sensors. One sensor can expose multiple measurements as separate devices. SmartThings devices that already use Matter can be paired directly with Google Home. The plugin skips those devices during discovery.

Homebridge 2.4 or later can also publish power, voltage, current, and accumulated energy from outlets that report those measurements. The plugin forwards the device's energy counter, including resets. Display and history depend on the Matter controller.

Matter and Apple Home share command routing and local events. When the event stream is unavailable, published Matter devices are refreshed periodically. Turning off the plugin's Matter setting removes its Matter devices from the bridge.

<details>
<summary>Zigbee brightness transitions</summary>

With the companion `zigbee-matter-light` Edge driver, Matter `MoveToLevel` can change brightness without changing On/Off and forwards the requested transition and `ExecuteIfOff` option. Device firmware determines whether it honors `ExecuteIfOff`. `MoveToLevelWithOnOff` uses SmartThings `switchLevel.setLevel`. Devices without the companion capability return an error for level-only changes that would otherwise risk turning the light on.

</details>

## Upgrade from `homebridge-smartthings-veon`

Back up Homebridge, then remove the old package before enabling SmartThings Local. Keep the existing child bridge username and storage to retain the bridge pairing. If uninstalling removes the platform settings, restore them with `"platform": "HomeBridgeSmartThings"`. Update any explicit package references in the `plugins` list or in a qualified platform name to `homebridge-smartthings-local`.

## Development

```sh
npm ci
npm run lint
npm test
```

Use Node.js 22.13 or later within a supported Node version line for development. The test suite starts local servers and needs access to loopback ports. See the [CI workflow](.github/workflows/build.yml) for the Homebridge and Node.js test matrix.

## Credits and license

Based on the original `iklein99/homebridge-smartthings` plugin. Released under the [Apache License 2.0](LICENSE).
