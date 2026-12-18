# How to monitor and check connectivity of the EUMETCast client

The Tellicast client provides a built-in web GUI for monitoring.

![EUMETcast UI](../images/eumetcast-ui.png)

Open your browser and go to:

`http://<VM-public-or-internal-IP>:8500`

The left-hand tabs allow you to view:
- **Overview** — overall connectivity status
- **Statistics** — file availability
- **Active Channels** — currently subscribed channels
- **Log File** — real-time or buffered logs
- **License** — licence information
- **Help** — additional documentation

> ⛔ If you would still like access to the TelliCast monitoring interface locally, we recommend restricting access to localhost by updating your `cast-client*.ini` files with the following two lines to be added under `[shell]` section:
> ```
> interface_address=127.0.0.1allowed_address=127.0.0.1 
> ```
> After applying these changes, please restart the TelliCast Client for the configuration to take effect (`sudo systemctl restart tellicast-client`).
> The `interface_address` and `allowed_address` settings ensure that the monitoring interface remains accessible locally while preventing external access.
> EUMETSAT is working on a permanent fix that would require authentication on the monitoring interface, which would make it possible to re-open remote access if desired.
> A new software release is expected soon. We will provide further updates as soon as they become available.
> If you have any questions or require assistance, please contact the EWC Support Team.

**Resources**
- [How to check file availability](./how-to-check-file-availability.md)
- [How to enable real-time logging](./how-to-enable-real-time-logging.md)

