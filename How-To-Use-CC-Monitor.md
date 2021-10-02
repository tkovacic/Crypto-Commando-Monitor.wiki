In order to use this tool you must identify what coin and fiat you want to trade against and configure the tool accordingly. You must also understand what delegation level you desire and what trade volume you desire.

Given you selected ADA as your coin and USD as your fiat.
Given you selected $0.05 cents as your delegation level.
Given you selected a trade volume of 20 ADA.

This program bases the day's trades off of yesterday's starting price (YSP).
Given a YSP of $1.00 USD / 1 ADA.

This program will generate 10 delegations. 
5 delegation levels above.
5 delegation levels below.

These delegations will be seperated in price by your provided delegation level based from the day's YSP.

```
DELEGATION10 => $1.25 => 5/5  trade volume order => buy/sell 20 ADA
DELEGATION09 => $1.2  => 4/5  trade volume order => buy/sell 16 ADA
DELEGATION08 => $1.15 => 3/5  trade volume order => buy/sell 12 ADA
DELEGATION07 => $1.1  => 2/5  trade volume order => buy/sell 8 ADA
DELEGATION06 => $1.05 => 1/5  trade volume order => buy/sell 4 ADA
YSP          => $1.00 => 1/10 trade volume order => buy/sell 2 ADA
DELEGATION05 => $0.95 => 1/5  trade volume order => buy/sell 4 ADA
DELEGATION04 => $0.9  => 2/5  trade volume order => buy/sell 8 ADA
DELEGATION03 => $0.85 => 3/5  trade volume order => buy/sell 12 ADA
DELEGATION02 => $0.8  => 4/5  trade volume order => buy/sell 16 ADA
DELEGATION01 => $0.75 => 5/5  trade volume order => buy/sell 20 ADA
```

If today's current price (TCP) breaks into the delegation above it will trigger a sell order and if it breaks into the delegation below it will trigger a buy order. Delegation 1 and 10 will trigger a full trade volume order. Delegation 2 and 9 will trigger a 4/5 trade volume order. Delegation 3 and 8 will trigger a 3/5 trade volume order. Delegation 4 and 7 will trigger a 2/5 trade volume order. Delegation 5 and 6 will trigger a 1/5 trade volume order.

If TCP breaks below Delegation Level 5 and crosses back up past the YSP it will trigger a sell order for 1/10 trade volume.
If TCP breaks above Delegation level 6 and crosses back below past the YSP it will trigger a buy order for 1/10 trade volume.

If DCA Mode is enabled then the program will never sell.
If DC Mode is enabled then the program will reset the YSP to the CP when DSP triggers.
If R Mode is enabled then the program will shift the YSP up or down depending on if the CP hits max or min delegation level.

<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme1.PNG?raw=true">

Your margins are the max coin and fiat you need on hand for that 24 hour period to account for possible max price jump or dump with a total in fiat to account for both.
Your holdings are the current coin and fiat you have on hand in your Coinbase Pro account.

<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme2.PNG?raw=true">
<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme3.PNG?raw=true">
<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme4.PNG?raw=true">
<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme5.PNG?raw=true">
<img src="https://github.com/tkovacic/Crypto-Commando-Monitor/blob/main/readme6.PNG?raw=true">