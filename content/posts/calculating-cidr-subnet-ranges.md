---
title: Calculating CIDR Subnet Ranges
date: 2024-01-26
draft: true
type: post
showTableOfContents: true
tags:
  - network
  - cidr
  - subnet
  - IP
  - binary
---
Okay, so I think what you're trying to do is the following:
- You have some random IP (eg. 192.168.15.248)
- You want to know what is the mask for that IP?

I think I understand your question. Any IP can have many possible subnets that it belongs to. 

It's important to note that subnets can contain any number of IPs described by `2^x` where `x < 32`. 1, 2, 4, 8, 16, etc., so `192.168.1.81/32` is the smallest subnet possible for that IP.

The only reason the Assessment says "we know that it is in the subnet 192.168.1.64/26" is because `192.168.1.64/26` is listed as an option in the diagram of the "network clouds". We can't deduce a subnet mask from looking at an IP address. Instead, we look at a _subnet mask_ and see if some IP falls within the range the mask indicates. 

In the example we were working earlier today, the IP was `192.168.1.81`

To see if `192.168.1.81` falls within the subnet range of `192.168.1.64/26` we should calculate the range of the subnet mask:
1. The mask tells us that 26 bits are assigned to the Network ID.
2. In binary, this network mask looks like `11111111.11111111.11111111.11000000`
3. In decimal Octets, it looks like `255.255.255.192`
4. How many IPs can we create with the remaining 6 bits? 
5. Well, 63 IPs, so in the range starts at 64 and goes up 63 more to 127 --> `192.168.1.64 - 192.168.1.127`
6. Check if original IP falls within this range. Yes it does, so it's in the subnet.


# Another Example
Let me try another one. 
Is  `192.168.15.248` in `192.168.14.0/18`?  (I made this up, so it could be gibberish :slight_smile: )

1. The mask says that 18 bits are assigned to the network ID.
2. The network mask in binary is eighteen 1s followed by fourteen 0s: `11111111.11111111.11000000.00000000`
3. The decimal octets are: `255.255.192.0` (I think)
4. How many IPs can we create with the remaining range? `2^x` or `2^14 = 16,384`
5. Hmm, well here its a bit different. We can ignore the forth octet because it has all 256 options available. Let's look at the third octet. Like our previous example, it has the first 2 bits for network ID, which leaves us with 0-63 possible values for that network ID octet.
So the range for this subnet is huge, from `192.168.0.0 - 192.168.63.255`
6. Check original to see if it is in this range. Yes, it is.

Why does the range start at `192.168.0.0` and not `192.168.14.0`?

Well, I think because the `/18` mask doesn't cover the bits used to specify `14` in binary.
It's easier to understand with the difference between these subnets: 
A) `192.168.63.0/18`
B) `192.168.64.0/18`
The binary mask for both is: `11111111.11111111.11000000.00000000`

But weirdly, the first one has a range starting at `192.168.0.0` and the second one has a range starting at `192.168.64.0`. Why?

Underneath the "mask,"  the two IPs are quite different in their 3rd octet:
```
Mask  11111111.11111111.11000000.00000000
      -----------------------------------
IP A  11000000.10101000.00111111.00000000
IP B  11000000.10101000.01000000.00000000
```


The mask tells us which bits are "locked" in whatever position they are in the network ID specified.

In IP A's binary representation, the range can't go any _higher_ because the first two 0s in the 3rd octet are locked: `.00111111.`
In other words, it is already at the highest value it can get to given the restrictions of the mask.  The start of the range is lower, because all of those 1s can be 0s because they aren't locked by the mask.

In IP B's binary representation, the range can't go any _lower_ because the first two digits are locked as `.01...` , or starting at decimal "64." But by the same reasoning, that zero in `.01...` means that the decimal value of the 3rd octet cannot go above 127.

Now, let's go back to `192.168.14.0/18`. Why does it start at `192.168.0.0` and not `192.168.14.0`?

```
Mask  11111111.11111111.11000000.00000000
      -----------------------------------
IP C  11000000.10101000.00001110.00000000
```

Like with IPs A and B, this one also has 0-63 _unlocked_ so that they can be any value. This allows the range to extend downward to include 0 - 63 (which includes 14, but doesn't start at it)


