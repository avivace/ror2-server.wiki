Welcome to the ror2-server wiki!

### Development commands

```bash
git clone https://github.com/avivace/ror2-server
cd ror2-server
docker build -t ror2ds .
docker run --rm -d -p 27015:27015/udp --name ror2-server ror2ds

# See container output with:
docker logs -f ror2-server

# Open console in RoR on Linux from CLI
wmctrl -R Risk && xdotool key ctrl+alt+grave
```