# Raspberry PI Client

This page contains advice from my observations during client configuration on Raspberry PI 3B.
Points below are subjective.

1. If you want stream 1080p 60fps gameplay, 40Mbps is a limit of raspi processor.
I've tried more than 40 Mbps and then raspi has got overheat and started dropping frames.
In my opinion 20 Mbps is enough for good quality stream without visible compression.
2. Nvidia GFE has list of paired devices and moonlight-embedded can also choose ip to connect.
I Advise to pair clients with every gaming VM by hand, because slave works randomly sometimes.
It has been tested on my hardware, but i can't guarantee it works everywhere.
