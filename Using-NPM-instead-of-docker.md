Steps (assuming dependencies are already installed):

Run server:  (terminal 1)

```bash
LOOPWORMS_API_KEY=xxx LOOPERLANDS_BACKEND_BASE_URL=https://backend.looperlands.io LOOPWORMS_LOOPERLANDS_BASE_URL=https://loopworms.io/DEV/LooperLands SIGNING_ENABLED=false node server/js/main.js
```

Build client: (terminal 2)

a. copy: configs/build_config.json to  client/config/build_config.json
b. from /bin work directory: ./build.sh

Start session: (terminal 3)
```bash
curl -X POST -H "Content-Type: application/json" -H "x-api-key: xxx" -d '{"walletId": "xxx", "nftId" :"xxx", "xp": 1000000, "mapId": "main", "checkpointId": "1"}' http://127.0.0.1:8000/session
```
copy session id

Run game: (browser)

navigate to: http://127.0.0.1:8000/?sessionID=xxx


For rebuilding client:
repeat step 2,3,4

For restarting gameserver:
kill process in terminal 1,
repeat step 1

replace xxx with the correct values for api-key, walletID, nftID & sessionID


Optional
Add a process-manager

Install pm2:  npm install pm2@latest -g
Create a ecosystem file ecosystem.config.js
with the following content:
```json
module.exports = {
    apps: [
        {
            name: 'gameserver',
            script: 'node server/js/main.js',
            watch: ['./server/js'],
            watch_delay: 1000,
            env: {
                NODE_ENV: "development",
                LOOPWORMS_API_KEY: "xxx",
                LOOPERLANDS_BACKEND_BASE_URL: "https://backend.looperlands.io",
                LOOPWORMS_LOOPERLANDS_BASE_URL: "https://loopworms.io/DEV/LooperLands",
                SIGNING_ENABLED: false,
            },
        }, {
            name: 'build-client',
            cwd: './bin',
            script: './build.sh',
            autorestart: false,
            stop_exit_codes: [0],
            watch: ['../client'],
            watch_delay: 1000,
        }
    ],
};
```


Now just start everything with pm2 start