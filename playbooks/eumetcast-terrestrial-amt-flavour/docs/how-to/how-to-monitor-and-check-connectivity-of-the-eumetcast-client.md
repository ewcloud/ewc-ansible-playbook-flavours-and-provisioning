# How to monitor and check connectivity of the EUMETCast client

> ⛔ The monitoring interphase of the current  TelliCast client version is affected by a known security vulnerability. 
> We recommend re-configuring access to said interface exclusively from localhost:
> 1.  Update the `[shell]` section of your `/etc/cast-client_*.ini` files, by adding the following two lines:
>     ```
>     interface_address=127.0.0.1
>     allowed_address=127.0.0.1
>     ```
> 2. Restart the TelliCast Client for the configuration to take effect by executing:
>    ```
>    sudo systemctl restart tellicast-client
>    ```
> A new release with a permanent fix to re-enable secure remote access on this interface, is planned for February 2027.
> If you have any questions or require assistance, please contact the EWC Support Team.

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

**Resources**
- [How to check file availability](./how-to-check-file-availability.md)
- [How to enable real-time logging](./how-to-enable-real-time-logging.md)

