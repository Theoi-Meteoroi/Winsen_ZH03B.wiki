Tested power usage and sampling behavior in Dormant mode.

1. If readings are taken while in Dormant mode, readings will be 0.
2. Power consumption drops to 0.02A with fan OFF.
3. Fan should be enabled before sample request, allow 10 seconds to obtain reliably stable air-stream sample. FanON command results in Q&A mode of operation ( explicit read command required ).  

Power consumption in stream mode:

0.07-0.08A while awaiting a read command (Q&A mode) or in interval between automatic (Streaming) reading output.
0.10A  while sending a reading.