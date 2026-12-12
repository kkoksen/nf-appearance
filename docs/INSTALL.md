# Installing nf-appearance

## Before you start

- A FiveM server (FXServer) for GTA V
- [ox_lib](https://github.com/overextended/ox_lib)
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Stop `illenium-appearance` if you run it: both cannot be active together

Start every required resource **before** `nf-appearance` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-appearance` folder into your server's `resources` folder. Do not rename it.
3. Import the SQL files in the `sql/` folder.
4. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-appearance
   ```
5. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-appearance` and the requirements are running.

[Back to the overview](../README.md)
