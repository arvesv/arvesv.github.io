---
date: '2026-12-23T23:34:23+01:00'
title: 'My Advice for Setting Up a Smart Home'
description: 'My advice when building a smart home: device roles, why to choose Thread/Matter, picking a hub, avoiding cloud lock-in, and real-world frustrations.'
tags: ["Smart Home"]
---

This is my introduction to setting up a smart home. Any technology advice given here has an expiration date, but I think this is current as of the end of 2026.

The most important advice: don’t do it unless you are willing to invest time, money, and a fair amount of frustration.

There are many vendors, protocols, and automation systems, and they do not necessarily talk to each other. Things have improved over the years, but there is still plenty of room for improvement.


## The Basics

A smart home system consists of one or more "smart" devices. A smart device plays one or more of the following three roles:

- Something that triggers events to start automations (e.g. motion detectors or switches)
- Something that runs the automations (e.g. smart hubs like Home Assistant or HomePod)
- Something that can be automated (e.g. smart light bulbs, vacuum cleaners, or speakers)

You need at least one device in each category. 

## The Protocols – How Devices Talk to Each Other

Smart home devices need to communicate with one another. In a newer IKEA smart home the motion sensor detects movement and notifies the IKEA hub using Matter over Thread. The automation running on the hub then instructs the light to turn on. In an older Philips Hue system, a Hue switch sends a Zigbee message to the Hue Bridge, which in turn sends a Zigbee message to the Hue bulb.

There are several protocols that smart home devices use to communicate:

- Matter/Thread
- Zigbee
- Z-Wave
- Network (Wi-Fi or wired)
- Bluetooth

You want to use as few of these protocols as possible. Today I try to choose devices that support Matter/Thread. Matter is the shared application standard that lets devices talk across ecosystems, while Thread is a low-power wireless mesh network (as opposed to Wi-Fi or Ethernet). The reasons Matter and Thread seem promising are:

- They work across major hubs like Home Assistant, Apple Home, Google Home, and Amazon Alexa.
- A Matter/Thread device can be controlled by multiple hubs simultaneously (at least 5).
- In my experience, Matter over Thread offers the lowest idle power consumption of all the protocols.

I unfortunately run all the protocols, with the exception of Z-Wave.

## The Hubs

The hub coordinates your smart home - it is the smart thing. It connects to all other devices and runs your automations. You may already own a hub, as newer versions of the Apple HomePod, Apple TV, Google Home speakers, and Amazon Echo can act as Matter hubs, and many also support Thread (as Thread Border Routers).

Other smart home manufacturers offer their own dedicated hubs, such as Aqara Hub, Samsung SmartThings Hub, IKEA DIRIGERA, Philips Hue Bridge, and others.

If basic hubs from Apple, Google, or Amazon do not meet your requirements, consider a dedicated smart home platform like Homey or the open-source Home Assistant. I personally use Home Assistant.

All hubs feature a companion mobile app for control. However, Google Home speakers, Apple HomePods, and Amazon Alexa devices also support voice commands to trigger events, making them good starting points.

Some devices, such as Roborock vacuums or Ledvance LED tubes, rely on the Tuya online platform for "hub" services. This is good in the sense that the devices can work without a hub,
but they require a working internet connection. The vendor also must keep the service running—if they pull the plug, the hardware can become unusable.
Even big vendors like Samsung [SmartThings](https://www.reddit.com/r/homeassistant/comments/1xovbi9/samsung_smartthings_becomes_useless_on_december_15/) can change their service to make it more expensive and/or less usable. 


## Think Twice Before Putting Equipment Behind Walls

It is tempting to install hidden relays and micro-modules behind wall switches and sockets. However, remember that all electronic hardware will eventually require maintenance, resetting, or replacing. Smart home devices are no exception. Opt for easily accessible setups.


## My Smart Home History, Frustrations, and Gotchas

I started with Philips Hue like a lot of people. They were first, they had an API and could be automated, and they were expensive. It worked. I had a starter kit (switch, hub, and a bulb) and I could control the light from the phone, a computer, or the switch.

Then I bought Samsung SmartThings. It also worked great. SmartThings could see the Philips Hue devices, as well as other SmartThings devices.

Then other vendors showed up, and they did not talk to SmartThings (everybody could control Hue, but not each other).

{{< figure src="/images/smartthings-and-philips-hue.jpg" alt="Samsung SmartThings hub and Philips Hue Bridge mounted side-by-side on a black pegboard" caption="SmartThings and Philips Hue – yesterday's heroes, present-day liabilities?" width="1405" height="945" >}}

Some specific gotchas I have run into along the way:

- Samsung SmartThings recently introduced a paid subscription requirement to integrate with Home Assistant – but that subscription is not sold in Norway. **Solution:** Integrate devices locally (e.g. using Tuya Local in Home Assistant) instead of relying on the SmartThings cloud service.
- Matter/Thread requires IPv6 support on your local network. **Solution:** Make sure [IPv6 is enabled on Home Assistant](/posts/homeitadmin/) and that IPv6 and mDNS/multicast are properly enabled on your router and network equipment.
- An external USB 3.0 SSD placed close to the Thread antenna caused severe wireless interference and connection instability. **Solution:** Use a shielded USB extension cable to position the radio dongle/antenna away from USB 3.0 interference sources.
- An outdoor light stopped working when the vendor stopped making it, cancelled its contract with Tuya for running the internet-based hub, and removed the companion app from the mobile app stores. **Solution:** Avoid cloud-dependent devices and prefer local protocols like Matter over Thread or Zigbee.

For tips on naming and grouping devices across multiple apps and voice assistants, see [Smart Home tips/frustrations](/posts/smarthomestuff/).


## In Short

- Start with a hub with Matter/Thread support that you may already own. Examples are Apple HomePod, Google TV Streamer, Apple TV, Alexa, or Google Home speaker.
- Invest in an automation platform like Home Assistant or Homey if/when you need more advanced automations.
- Choose Matter/Thread-based devices. IKEA has a good range at the moment.
- Things will fail.

Good luck, you might need it 🙂
