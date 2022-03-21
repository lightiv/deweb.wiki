![DEWEB](https://dws-images.s3.filebase.com/logo_DWS.png)

# Deploy a DWEB sentry/validator to Akash  

We are going to use the Akashlytics Deploy tool  

## Step 1. Create and fund an Akash address.  

You can use a wallet such as Cosmostation (https://wallet.cosmostation.io/cosmos) or Keplr (https://www.keplr.app/) to create an Akash wallet address.

Places to buy AKT:  

[Osmosis Zone](https://app.osmosis.zone/?from=AKT&to=OSMO)  
[Gate.io](https://www.gate.io/signup/3404004)  
[BitMax](https://m.bitmax.io)  
[Bithumb Pro](http://Bithumb.pro)  
[DigiFixnex](http://digifinex.com)  

Send the AKT you purchased to you address created with the wallet you chose above.  

## Step 2.  Get the deploy tool for you OS version:  

[Akashlytics](https://akashlytics.com/deploy)  

Install the Deploy Tool and add your wallet by restoring the wallet address from above using the mnemonic.  Follow the on screen instructions to create a wallet.  

## Step 3. Deploy DeWeb to the Akash

We are using a deployment image that will allow you to SSH into the deployment.  I have chosen this method so that you do not have to learn the Akash SDL or need to learn how to create Docker images and installation scripts.  This method allows you to configure your node in a matter you are accustom to.  

#### Enter your password:  
![Akashlytics Deploy Login](https://akashlytics-skynet.s3.filebase.com/1-A-Deploy-Login.png)  

#### Create the Dployment:
![Deployment Step 1](https://akashlytics-skynet.s3.filebase.com/2-Create-Deployment.png)

#### Verify the Deployment Certificate:
If this is invalid. Go back to the Dashboard (Logged In Screen) and create a new certificate.  

![Verifying Certificate](https://akashlytics-skynet.s3.filebase.com/3-Verify-Certificate.png)  

#### Select Empty  

![Choose Deployment Template](https://akashlytics-skynet.s3.filebase.com/4-Select-Empty.png)  

#### Paste the following into the box below:  

![Create Deployment](https://akashlytics-skynet.s3.filebase.com/5-Paste-The-Following.png)

```
---
version: "2.0"

services:
  web:
    image: paullovette/cosmos-node-ready_go1.18
    env:
      - sshport=<CHOOSE_ALTERNATE_PORT_SUCH_AS_2222)
      - pubkey=<YOUR_SSH_KEY_PAIR_PUBLIC_KEY>
  
    expose:  
      - port: <SSHPORT_FROM_ABOVE>  
        as: <SSHPORT_FROM_ABOVE>  
        to:  
          - global: true  
      - port: 26656  
        to:  
          - global: true  
      - port: 26657  
        to:  
          - global: true  
      - port: 1317  
        to:  
          - global: true  
      - port: 9090  
        to:  
          - global: true  
  
profiles:  
  compute:  
    web:  
      resources:  
        cpu:  
          units: 1  
        memory:  
          size: 4Gi  
        storage:  
          size: 150Gi  
  
  placement:  
    westcoast:  
      pricing:  
        web:  
          denom: uakt  
          amount: 100  
  
deployment:  
  web:  
    westcoast:  
      profile: web  
      count: 1  
```  






 

