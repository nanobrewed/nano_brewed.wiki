# This is a writeup to familiarize yourself with both the Nano node RPC as well as Raspberry Pi electronics needed to build a kegerator.
*This is not written as a discrete tutorial, rather a guide on on how to set up the Nano node RPC server and client such that transactions can be made from Python. If you follow along with this guide, you will need to delete lines of code that execute our transactions. You should be quite familiar with Python, and know the difference between 'GET' and 'POST'. Be careful when testing, you might lose your Nanos and I won't be responsible.*

*Also, be careful when working with electronics, and please only attempt if you have some experience.-- I can't and won't guarantee that they won't catch on fire. I had one transistor blow up.*

There are a lot of steps that went into producing this. Brewing beer, building a keezer, installing KivyPie and writing a Kivy App, communicating with a full Nano node, and tying in electronics. I'm working on writing it all up.

1. [Setting up a full Nano Node](#setting-up-a-full-nano-node)
    1. [Download Nano node](#download-nano-node)
    2. [Configue node to allow for 'control'](#configure-wallet-to-allow-for-control)
    3. [Find the IP address for your node](#find-the-ip-address-for-your-node)
    4. [Test RPC through browser](#test-rpc-through-browswer)
    5. [Test RPC through python](#test-rpc-through-python)
2. [Python code for transactions](#python-code-for-transactions)
    1. [Generate accounts](#generate-accounts)
    2. [Convert raw to Nano](#convert-raw-to-nano)
    3. [QR code generator](#qr-code-generator)
    4. [Open account via State Block](#open-account-via-state-block])
    5. [Create send blocks](#create-send-blocks)
    6. [Create receive blocks](#create-receive-blocks)
    
## SETTING UP A FULL NANO NODE


The kegerator software will need to send and receive Nano, create accounts, and check balances. The best way to do this is to set up our own full node. Since the Raspberry Pi might explode if we tried to run Kivy in addition to a full node, it is best to have the node running from a more powerful computer on your wireless network. Boht our node computer and our Raspberry Pi will connect to a home wireless LAN.

### Download Nano node

The developer’s wallet is a full node running the most recent version of Nano (16.3 at this time), and can be found at [https://nano.org/en](https://nano.org/en). Download and install, and create a new account. This account actually be used for anything.

### Configure wallet to allow for control

Once the node is installed, we will need to access it from our RaspberryPi (or any other computer on the network). Since all routers are firewalled by default, it will only be available from inside our own network. To make it available, find the config.json file
```
Windows: c:\Users\<user>\AppData\Local\RaiBlocks
MAC: /Users/<user>/Library/RaiBlocks
Linux: /home/<user>/RaiBlocks
```
and open it with your favorite text editor.

Under “rpc”, “address” should be set to "::ffff:0.0.0.0", and “enable_control” should be set to “true”

“rpc_enable” should be set to “true”

I don’t remember the defaults, but make the changes if needed, save the file, and start the node.

### Find the IP address for your node

The node and its features will be available by RPC, such that we can send and receive from our RaspberryPi while having the node running on a separate computer. To do this, we simply need our nodes internal IP address. On windows, open the command line and type “ipconfig”. Your node’s (computer’s) has already been assigned by the router, and it is under IPv4 address. In my case, it was “192.168.3.103”, and yours probably looks similar. This may change every time your computer goes through a power cycle, but can be held constant if you configure your router to do so.

### Test RPC through browser

A simple test—from any device connected to your home network, open a browser and type [http://192.168.3.103:7076/](http://192.168.3.103:7076/) , with the IP address, obviously, being your node’s. The port number at the end specifies on your computer which program traffic goes to. In this case by default, our node is being run on port 7076. You should get a response:

```
{

"error": "Can only POST requests"

}
```

**Success!** This error happens because we didn’t tell our node to actually do anything (we asked it for information via GET). When we use our node, we will need to issue commands via POST, with data such as account names, and it will respond.

### Test RPC through Python

*It's worth noting that someone has already written Nano RPC bindings for python (https://github.com/nano128/nanopy). I still felt it was a great exercise writing it myself, but these are a bit more complete.*

Now for a a real test, using Python to send and receive information. To do this, we will make use of pycurl, which can manage http traffic from a python interpreter. First make a generic function (perform_curl) so we don’t have to retype a lot of the same code. Next, we will write the function to check an account balance (which will actually double as verifying there is a pending transaction with a correct amount).
```python
import pycurl
import json
from io import BytesIO

def perform_curl(data=None, URL=None):
	if URL is None:
		URL = '192.168.3.103:7076'
	c = pycurl.Curl()
	c.setopt(c.URL, URL)
	buf = BytesIO()
	if data:
		data = json.dumps(data)
		c.setopt(pycurl.POSTFIELDS, data)
	c.setopt(c.WRITEFUNCTION, buf.write)
	c.perform()
	results = buf.getvalue()
	results = results.decode("utf-8")
	results = json.loads(results)
	buf.close()
	return results

def check_balance(account, amount=None, URL=None):
    data = {
        "action": "account_balance",
        "account": account
    }
    results = perform_curl(data, URL)
    if amount is None:
        return [int(results['balance']), int(results['pending'])]
    else:
        return int(results['pending']) == amount

print(check_balance('xrb_1111111111111111111111111111111111111111111111111111hifc8npp'))
```

Our output [0, 207034076034226133413773082289554618448] is a list with the account balance and pending amount. In the example, the check_balance function call first builds a Python-friendly dictionary from our data, and sends the information to our perform_curl function. This function converts our data into a JSON string the node understands, and issues the command (which is an account check). The node response (a JSON string) is converted into a python dictionary, and handed back to the check_balance function. Finally, this function converts it to a handy list for us. This scheme, dataàperform_curlàresponse will be used for almost every RPC command from Python when we configure our wallet. Before continuing, emove the last line of code, unless you want to keep checking that account's balance. 

## PYTHON CODE FOR TRANSACTIONS

We will need several functions to have a full featured python Nano wallet

1. Checking account balance
2. Generating accounts
3. Generate and process State blocks (open, receive, and send)
And several helper functions for doing that
4. Convert Nano to Raw (and vice-versa)
5. Get block hash for most recent block on account
6. Get block information by hash
7. QR Codes!

### Generate accounts

Add this function somewhere near the top of the file:
```python
def generate_account():
    data = {"action": "key_create"}
    return (perform_curl(data))
```

This function will simply ask our RPC to do a “key_create” command. The response will be a dictionary with the ‘private’, ‘public’, and ‘account’. This doesn’t actually make an account or modify the network, it merely gives us an available key pair that we could use when we’re ready to transfer money.

### Convert raw to Nano

What we see as a Nano is actually 10^30 raw units. Blocks require raw amounts, expressed as integers, to be used. We need an easy way to convert from Nano to raw and back.
```python
def nano_to_raw(amount):
    return round(int(amount*10**30), -20)


def raw_to_nano(amount):
    return amount/10**30
```

For nano to raw, we have a slight problem. Nanos are almost always floats, which are only accurate to so many decimal places. In Python even if it looks like a nice even number (like 4.0), it’s not. Nano’s state blocks need to have *precise* integers, which are never produced with simple float arithmetic. To produce a correct integer, we need to round it. In this case, I have rounded to the 20th decimal place, which is good enough for most transactions. For raw to Nano, there will also be an error. This isn’t so important though since we’re not trying to make blocks with it.

### QR code generator

Let’s generate two accounts and private keys and a QR code for adding Nano. These are not secure by any means, so don’t put a large amount of Nano in them Label them ‘account1’, ‘key1’, and ‘account2’, ‘key2’, such that:
```python
account1 = '<account1>'
key1 = '<key1>'
account1 = '<account1>'
key1 = '<key2>'
```
We’ll be using these for testing. Add import lines:
```python
import qrcode
```

and a function:

```python
def generate_qr(account, amount=0):
    account_amount = 'xrb:%s?amount=%s' % (account, amount)
    qr = qrcode.QRCode(
                        version=1,
                        error_correction=qrcode.constants.ERROR_CORRECT_L,
                        box_size=10,
                        border=4,
    )
    qr.add_data(account_amount)
    img = qr.make_image(fill_color='black', back_color='white')
    return img
```

Our QR code generator accepts *raw* units, not Nanos. And for the sake of convention, everything with our node commands uses raws, not Nanos.

Now, load account1 with 0.01 Nano (**you might lose this if you don’t keep track of your accounts and keys!**) by scanning the QR code generated by:

```python
generate_qr(account1, nano_to_raw(0.01)).show()
```

and send. Give it a few seconds, remove that line of code (unless you want to see a qr code again) then try checking the balance:

```python
print(check_balance(account1))
```

Now, we can actually open the account!

### Open account via State Block

In the newest version of Nano, all blocks are “State Blocks”. The node software recognizes what information is contained in a block and automatically figures out what it's supposed to do. For the sake of the tutorial, I’ll still refer them as Open, Receive, or Send.


We need a few specific things in order to build an open block
1. The account being opened (‘account’)
2. A representative for the money coming into the account. By default I use the BrainBlocks rep (‘representative’)
3. The new balance of the account being opened (‘balance’)
4. The hash of the send block that added money to the new account (‘link’)
5. The private key of the account being opened (‘key’)

If you look ahead,  you’ll realize that an Open block is *actually* pretty similar to a receive block! The only difference is the ‘previous’ data is ‘0’ as opposed to.

We need two helper functions in order to get the required data: one to get pending transactions for an account (get_pending) and one to get block information by its hash (get_block_by_hash). Below are our three functions

```python
def get_block_by_hash(hash):
	data = {
    		"action": "block",
    		"hash": hash
	}
	results = perform_curl(data)
	return json.loads(results['contents'])


def get_pending(account, count=-1):
    data = {
        "action": "pending",
        "account": account,
        "count": str(count)
    }
    return perform_curl(data)


def open_block(account, key, rep=None):
    """
    :param account: str account to open
    :param key: str account private key
    :param rep: str representative
    :return: str block-string for json
    """
    if rep is None:
        rep = "xrb_1brainb3zz81wmhxndsbrjb94hx3fhr1fyydmg6iresyk76f3k7y7jiazoji"
    sent_hash = get_pending(account, -1)["blocks"][0]
    previous_exists = False
    try:
        get_previous_hash(account)
        return "Previous block exists. Use receive."
    except:
        pass
    sent_block = get_block_by_hash(sent_hash)
    sent_previous_hash = sent_block['previous']
    sent_previous_block = get_block_by_hash(sent_previous_hash)
    amount = (int(sent_previous_block['balance']) - int(sent_block['balance']))
    data = {
        'action': 'block_create',
        'type': 'state',
        'previous': '0',
        'account': account,
        'representative': rep,
        'balance': amount,
        'link': sent_hash,
        'key': key,
    }
    results = perform_curl(data)
    return results
```
First, we get a list of hashes for Send blocks pointing at our new account via the “get_pending” function. It returns a list of transactions, the most recent which we will use as our ‘link’.
Next, we need the new account balance… We know the account was zero before, but you’ll find in the “sent block” that there is no amount... I found this very confusing at first. This is because Nano records and verifies balances, not transaction amounts! Online node explorers calculate transaction amounts for convenience, but they’re not actually part of the protocol.
To get our account’s new balance, we need to look at the difference between the “sent block” balance and its previous block balance. The “sent block” has the previous block’s hash in it, which we can use to recover the balance at the time. Finding the difference (plus zero) is our accounts new balance.

When we run the function, we get a dictionary with a ‘block’ term. The ‘block’ looks like unparsed text-- that’s OK! That’s what the node recognizes. We can submit the block by funneling the output into this function:

```python
def process_block(block):
    data = {"action": "process"}
    data["block"] = block['block']
    return perform_curl(data)
```

Or for convenience, package it all into one function:

```python
def open_account(*argv):
    results = process_block(open_block(*argv))
    return results
```

and create/submit an open block like such
```python
open(<account1>, <key1>)
```
with <account1> and <key1> being the account name and the private key. It should return the block hash.

Be sure to remove that last line of code, else you will get an error if you re run it. This also applies to our send functions!
### Create send blocks
Now to send some Nano from our account1 to our account2. Send blocks (aka state blocks with 'send' information) work almost the same way as receive blocks. To send we need:
1. The sending account (origin)
2. The sending account private key (key)
3. The new sending account balance (as calculated with our amount) (balance)
4. The receiving account (link)
5. The representative (representative)
6. The previous block hash (previous)

To calculate the new account balance, find the current account balance (via check_balance), and subtract the amount being sent. For the previous block hash, simply use the get_previous_hash, which returns the most recent block hash on the sending account.
```python
def send_block(origin, key, amount, destination, rep=None):
    balance = check_balance(origin)[0]
    balance = int(balance - amount)
    previous = get_previous_hash(origin)
    if rep is None:
        rep = "xrb_1brainb3zz81wmhxndsbrjb94hx3fhr1fyydmg6iresyk76f3k7y7jiazoji"
    data = {
        "action": "block_create",
        "type": "state",
        "previous": previous,
        "account": origin,
        "balance": balance,
        "link": destination,
        "representative": rep,
        "key": key
    }
    results = perform_curl(data)
    return results
```
this returns a block in a ready-to-use format. We can package it for convenience like our open block

```python
def send(*argv):
    results = process_block(send_block(*argv))
    return results
```

try sending from account1 to account two by adding the line
```python
send(account1, key1, nano_to_raw(0.01), account1)
```
which should crate the block and submit it to the network.

once finished, we can open account two

```python
open_account(account2, key2)
```
wait for the block to process, and send it back!
```python
send(account2, key2, nano_to_raw(0.01), account1)
```
### Create receive blocks
Since account2 is already open, we will receive instead of open. This is very similar, except we need to find the previous balance (it may or may not be zero), and the block needs its previous block hash on the account. 
```python
def receive_block(account, key, sent_hash, rep=None):
    """
    :param account: str account to open
    :param key: str account private key
    :param rep: str representative
    :return: str block-string for json
    """
    if rep is None:
        rep = "xrb_1brainb3zz81wmhxndsbrjb94hx3fhr1fyydmg6iresyk76f3k7y7jiazoji"
    previous = get_previous_hash(account)
    sent_block = get_block_by_hash(sent_hash)
    sent_previous_hash = sent_block['previous']
    sent_previous_block = get_block_by_hash(sent_previous_hash)
    amount = (int(sent_previous_block['balance']) - int(sent_block['balance']))
    amount = check_balance(account)[0] + amount
    data = {
        'action': 'block_create',
        'type': 'state',
        'previous': previous,
        'account': account,
        'representative': rep,
        'balance': amount,
        'link': sent_hash,
        'key': key,
    }
    results = perform_curl(data)
    return results
```
and for convenience, we can write a function to simply receive *all* pending transactions
```python
def receive_all(account, key, rep=None):
    hashes = []
    sent_hashes = get_pending(account)["blocks"]
    if len(sent_hashes) < 1:
        return "No Pending Transactions."
    else:
        for sent_hash in sent_hashes:
            results = process_block(receive_block(account, key, sent_hash, rep))
            hashes.append(results)
    return hashes
```
and run it with the command
```python
receive_all(account2, key2)
```
Congrats! We have successfully generated accounts, sent Nano and received Nano. This code probably isn't that secure or trustworthy, so I wouldn't use it for any enterprise applications.

For our kivy app, all we will be using is the generate account functionality and check balance.

## CONFIGURE FLOWMETER AND VALVE
To dispense the beer, valves will open and close and flowmeters will monitor the flow, all controlled from the Raspberry Pi. There are a few complications with the this. The Raspberry Pi is not capable of powering the valves, so we will use an external 12v power supply. Also, the signal for the flow meter is 50% duty cycle pulses of ON or OFF. At our estimated flow rate (2 oz/sec), the pin will cycle from ON to OFF 27 times a second (450(pulses/L)/33 (oz/L)*2(oz/sec). Luckily our Kivy app runs at ~70 HZ, which is enough to poll the flowmeter two times per pulse (i.e. barely enough).

## The Kivy App
The Kivy app is holding on by a thread, and I put it together in a very non-standard way.