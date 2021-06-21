## Logs

You can find logs for TinyPilot through the following commands:

### Application log export

If you can access the TinyPilot web UI, you can find your logs under System > Logs.

![image](https://user-images.githubusercontent.com/7783288/115303805-13597a80-a132-11eb-802b-33c24ecfcae6.png)

If you're not able to access the TinyPilot web UI, you can run this command instead from your TinyPilot device.

```bash
/opt/tinypilot/dev-scripts/dump-logs
```

### Browser console logs

If the TinyPilot web app is misbehaving, the first place to check is the JavaScript console. You can find this in most browsers by right clicking the screen, clicking the "Inspect" item, and then selecting the "Console" tab:

![image](https://user-images.githubusercontent.com/7783288/122814840-ba79a000-d2a2-11eb-9c88-6814886f2781.png)

![image](https://user-images.githubusercontent.com/7783288/122814885-c82f2580-d2a2-11eb-8025-149f2fbae943.png)


### TinyPilot server

TinyPilot runs on the device as a Python server. This app usually has the most instructive logs:

```bash
sudo journalctl -u tinypilot
```

### uStreamer

TinyPilot uses [uStreamer](https://github.com/pikvm/ustreamer) for video streaming. Check logs here if you're having issues seeing the remote screen.

```bash
sudo journalctl -u ustreamer
```

### nginx

TinyPilot uses nginx as a web frontend to manage incoming connections. Problems usually aren't in nginx, but it's worth checking if none of the previous logs reveal anything useful.

```bash
sudo journalctl -u nginx
sudo tail -n 100 /var/log/nginx/error.log
```

You can safely ignore errors that look like this:

```text
2020/09/24 12:11:00 [error] 799#799: *254 connect() failed (111: Connection refused) while connecting to upstream, client: 192.168.1.106, server: tinypilot, request: "GET /socket.io/?EIO=3&transport=polling&t=NJ0uTPQ HTTP/1.1", upstream: "http://127.0.0.1:8000/socket.io/?EIO=3&transport=polling&t=NJ0uTPQ", host: "tinypilot", referrer: "http://tinypilot/"
```

Those usually just mean that TinyPilot's backend restarted while a user was connected.

## Diagnostics

### Troubleshooting keyboard/mouse issues

If TinyPilot fails to forward keystrokes, one way to debug is by checking if you can write to the keyboard interface from the command line:

```bash
# Should type "Hi" on the remote screen
echo -ne "\x20\0\xb\0\0\0\0\0" > /dev/hidg0 && \
  echo -ne "\0\0\xc\0\0\0\0\0" > /dev/hidg0 && \
  echo -ne "\0\0\0\0\0\0\0\0" > /dev/hidg0
```

When these commands hang indefinitely, it means that your USB-C cable does not work. It might not support USB OTG or it may be damaged. Swapping with a good cable should fix the problem.