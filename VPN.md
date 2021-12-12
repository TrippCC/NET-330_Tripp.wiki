Authentication Header: 
* Header added to IP packet
* Includes:
     * Security Parameters Index (SPI): 32 bit identifier to tell recipient which IPSEC “conversation” this packet belongs
     * Integrity Check Value (ICV): The output (aka Message Digest) from a hash function (MD5, SHA-2...) performed on the IP packet.

Encapsulating Security Payload(ESP):
* Uses agreed upon encryption algorithm and keys to encrypt payload
* Transport Mode encrypts layers 4-7 of original packet
* Tunnel Mode encrypts layers 3-7 of original packet
* Authentication is optional
   * Uses ICV just like AH

Transport Mode: Only the payload is authenticated/encrypted

Tunnel Mode: Entire packet is authenticated/encrypted 

Security Association (SA): 
* The set of algorithms and keys used to encrypt and/or authenticate one direction of a flow.
* Therefore, normal bi-directional traffic requires a pair of SA’s to secure the flow
* Devices keep track of SA’s in the Security Association Database (SADB)
* Security Parameter Index (SPI) is an SA’s 32-bit index id in the SADB
* The SPI plus the destination IP uniquely identifies the SA for a packet

* Internet Key Exchange (IKE) is the set of protocols used to up a Security Association (SA)
* Internet Security Association and Key Management Protocol (ISAKMP) 
is the negotiation protocol that lets two hosts agree on how to build an IPsec security association (SA).
* IKE uses ISAKMP to set up the SA for IPsec to use. \


* ISAKMP separates negotiation into two phases.
   * Phase 1: "Main Mode"
      * Creates a secure channel for IKE to exchange SA key material
   * Phase 2: "Quick Mode" 
      * Uses the first channel to exchange key material
      * Creates the tunnel that protects the actual data.
