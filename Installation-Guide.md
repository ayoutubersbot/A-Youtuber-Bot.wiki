_This guide is based off of [Instructure's Canvas Production Start](https://github.com/instructure/canvas-lms/wiki/Production-Start)._

These instructions will walk you through how to get a production-ready instance of our open source Discord bot for YouTuber's (AYB) running and serving your subscribers. If you just want to play around with AYB and get the simplest instance running possible, please feel free to skip some steps.

If you need help installing AYB or troubleshooting your installation, your best bet is to join the community Discord server and ask specific questions there. It's likely that somebody else has already tackled the same problem.

For the sake of this guide, a server is the server in which the bot is hosted and a guild is the Discord server.

# Prerequisites

We assume you are minimally familiar with server configuration and management - specifically, Node.JS and/or process manager setups. It also doesn't hurt to have a small working knowledge of Git, Discord.JS, and databases. We'll point out in this tutorial places where you may need to go learn about these components.

Secondly, this tutorial is targeting POSIX-based systems (like Mac OS X and Linux). This tutorial was written and tested using Ubuntu 18.04 LTS. If you have a different system, consider setting up a server or virtual machine running the latest Ubuntu LTS. We'll assume you've either done so or are familiar with these working parts enough to do translations yourself.

Finally, AYB doesn't eat a lot of RAM. 2 GB of RAM is plenty. For storage space, it depends largely on how many add-ons you wish to add and how many people are in your server. We recommend giving 1 GB of storage.

