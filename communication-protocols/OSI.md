# OSI (Open Systems Interconnection model)

## Layers

<ol reversed>
<li>
<h3>Application</h3>

- Data
- High-level APIs, including resource sharing, remote file access

</li>
<li>
<h3>Presentation</h3>

  - Data
  - Translation of data between a networking service and an application; including character encoding, data compression, and encryption/decryption

</li>
<li>
<h3>Session</h3>

  - Data
  - Managing communication sessions, i.e., a continuous exchange of information in the form of multiple back-and-forth transmissions between two nodes

<li>
<h3>Transport</h3>

  - Segment, Datagram
  - Reliable transmission of data segments between points on a network, including segmentation, acknowledgement, and multiplexing

</li>

<li>
<h3>Network</h3>

  - Packet
  - Structuring and managing a multi-node network, including addressing, routing, and traffic control

</li>
<li>
<h3>Data link</h3>

  - Frame
  - Reliable transmission of data frames between two nodes connected by a physical layer

</li>
<li>
<h3>Physical</h3>

  - Bit, Symbol
  - Transmission and reception of raw bitstreams over a physical medium

</li>
</ol>
