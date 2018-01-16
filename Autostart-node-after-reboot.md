`cd smartholdem-node-a`

`git pull`

`npm install pm2 -g`

`pm2 start app.js`

`pm2 startup`

the result of the command is approximately the following: sudo env PATH = $ PATH: /home/smartholdem/.nvm/versions/node/v6.9.5/bin/home/smartholdem/.nvm/versions/node/v6.9.5/lib/node_modules/pm2 / bin / pm2 startup systemd -u smartholdem --hp / home / smartholdem

execute the generated command and reload

`sudo reboot`

after reboot, test the work of the node

`cd smartholdem-node-a`

`bash console.sh`