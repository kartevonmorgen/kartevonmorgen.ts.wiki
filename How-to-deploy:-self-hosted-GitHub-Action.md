## Instructions
1. create a user `adduser <user>`
1. add user to sudo group `adduser <user> sudo`
1. login to the user `sudo su - <user>`
1. install [nvm](https://github.com/nvm-sh/nvm)
1. close and reopen your terminal to start using nvm
1. install latest long-term support node `nvm install --lts`
1. use the latest long-term support node `nvm use --lts`
1. install pm2 globally `npm install pm2 -g`
1. add self-hosted runner on the server [source](https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners)
1. run the runner as a service on the server [source](https://docs.github.com/en/actions/hosting-your-own-runners/configuring-the-self-hosted-runner-application-as-a-service)

## GitHub Action file
the YAML file is placed [here](https://github.com/kartevonmorgen/kartevonmorgen.ts/tree/develop/.github/workflows)

## Issues
[project works on local machine but not the GitHub actions #84](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/84)