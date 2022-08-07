Router how to perform routing?
⦁	Ingress interface receives traffic 
⦁	L-2 Address removed or check 
⦁	L-3 Destination Lookup 
⦁	Change TTL Filed to -1 (Decrement): IP Header contain TTL Field
⦁	Check routing table for exit interface
⦁	L-3 Header rewrite for checksum after changes in TTL 
⦁	L-2 info Rebuilt 
⦁	Exit from egress interface

Router is a device that performs routing between different networks. 
Route selection process in router if no PBR then check 1. Longest match, 2-AD, 3-Metrics 
