**An architecture for software defined wireless networking**

An introduction to SDNs for wireless networks.

**An energy-aware multipath-TCP-based content delivery scheme in heterogeneous wireless networks**

Considers an improvement on a method of increasing throughput (Multi-Path TCP) that utilizes LTE and Wi-Fi at the same time. The improvement is to decrease the energy consumption since using two radios at the same time can be costly.

**Wireless communications, networking, and positioning with unmanned aerial vehicles [Guest Editorial]**

This is just a brief editorial that is important only because it mentions the use of Zigbee for a UAV network.

**Dual-stack single-radio communication architecture for UAV acting as a mobile node to collect data in WSNs**

802.15.4 radios used with two different protocol stacks on a UAV. The UAV collects data from cluster heads over the minimal WSN stack before re-transmitting the data to the base station using the 6LoWPAN protocol. UAV is treated as a "data mule". Includes information about QoS and reliability protocol elements.

**Software defined mobile sensor network for micro UAV swarm**

Introduces (no implementation or testing of) SDN with LTE and Wi-Fi in which the LTE connection provides access to the "swarm SDN controller" which has a global view of the network while Wi-Fi facilitates communication between the agents. 2.4GHz and 5.8GHz mentioned as well as 433MHz, LTE, and UMTS.

**Taking Drones to the Next Level: Cooperative Distributed Unmanned-Aerial-Vehicular Networks for Small and Mini Drones**

Considers some basics of UAV network structure/architecture. The primary focus is on algorithms for gateway selection in which the gateways are the leaders of clusters. No radio technology mentioned.

**Bluetooth network for micro-uavs for communication network and embedded range only localization**

Uses special Bluetooth mesh hw/sw to implement a communication network that also provides ranging. The usage scheme is a little awkward as it requires some UAVs to remain static and others to move for localization to work.

**Heterogeneous ad hoc networks: Architectures, advances and challenges**

Introduces HANETS (heterogeneous ad-hoc networks) which is a essentially a collection of homogeneous groups of ad-hoc devices connected together through gateways. Some good starting points on energy aware routing/operation as well as ad-hoc network security.

**Optimizing content dissemination in vehicular networks with radio heterogeneity**

Information dissemination algorithm that chooses the optimal vehicles to receive a piece of data of interest over the high-cost link. Could possibly be extended to the multilayer case found here. Must have a delay tolerant network.

**Multi-radio heterogeneous networks: Architectures and performance**

A little vague, but addresses the amount of coordination between LTE and Wi-Fi. The most interesting things are the metrics mentioned such as on-time throughput which can be used to assess the capability of the system to support delay sensitive traffic.

**WEBee: Physical-Layer Cross-Technology Communication via Emulation**

Very interesting way to use both WiFi and Zigbee at the same time. Zigbee frames emulated with WiFi by cleverly crafting WiFi packet payloads. It is even possible to do parallel communication. No need to modify hardware.

**Bluetooth low energy performance and robustness analysis for inter-vehicular communications**

Good data on how different mobility scenarios affect number of packets sent, delivery ratio, and latency. Also a proof of concept for a simple multi-hope scenario over bluetooth by switching from central to peripheral mode. Also analyzed the effect of constant traffic on WiFi channels 1, 6, and 11 on BT round trip time.

**A negotiation-based networking methodology to enable cooperation across heterogeneous co-located networks**

Structuring a network based on high level goals. The 'incentive-based networking' introduced is interesting because it is very similar to QoS or service requests that we have been considering. Different methods covered to help with certain incentives. Relevant research directions at end.