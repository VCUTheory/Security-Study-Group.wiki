###Federated Byzantine Agreement System
FBAS is comprised of a quorum function and a set of nodes. A quorum slice is a subset of a quorum convincing a particular node of a slot. Each participant keeps a list of \textit{important} (subjectively) nodes. This FBA System deals with the problem of updating a distributed state (like a block chain). It negotiates the updates to apply and avoids contradictory states. Each update is a unique \textit{'slot'} from which internal dependencies may be inferred. This FBAS is responsible for generating consensus among all these nodes on a specific slot. Any node x may 'safely' update a slot s when it has safely applied updates to s's dependencies (i.e., you can not generate block in slot 10 without blocks 1 through 9 already being settled). This assumes that all functioning nodes will eventually agree on the contents of slot s and this is irreversible once externalized. An FBA system is a loose confederation of nodes that are members of one or more slices.
#Trust Assumptions
participants fail to satisfy trust dependencies. That is, the parties that enough members deem important are not trustworthy.
All nodes will eventually agree on the contents of some slot s.
Assertions for contents cannot be forged, and is guaranteed by public key infrastructure (PKI).
When enough nodes assert a statement for slot s, no functioning node will ever contradict that statement. A sufficient number of nodes a quorum slice.
Nodes may have multiple slices in the event of a failure. Any one of which is enough to convince it of a statement in s.
The liveliness assumption is weak because it allows for perpetual preemption. This is a state in which consensus remains forever possible where the network continually thwarts it by delaying or reordering messages.
A node enjoys safety and liveliness based on: 1) the quorum slices selected, 2)which nodes are ill behaving, and 3) the protocol itself and network behavior.
Assuming the network eventually delivers a message between well behaved nodes but otherwise reorders or delays these messages.
The ability to delete a node from a quorum slice, in other words, modify a FBAS <V, Q> s.t. removing ill behaving node b from the picture: <V,Q> - b. It is each nodes responsibility to ensure that the quorum function of node v does not violate quorum intersection Q(v).
The protocol should enable safety without knowing a priori that certain nodes are ill behaving.
The DSets in a FBAS is determined a priori by quorum function Q. Well and Ill behaving nodes are determined at run-time based on behavior.
Quorum intersection among well behaved nodes is the most important guarantee of safety.
Safety and ratification is limited to intact nodes
Messages/votes are carefully constructed to ensure statements are irrefutable or neutralizable in event of getting stuck.
##Quorum and Quorum slice

 Nodes are categorized as either well behaving or ill behaving. Well-behaving nodes select sensible quorum slices and follows the protocol and eventually responds to all requests. Ill behaving nodes may act arbitrarily and thus may be considered byzantine failures. The purpose of this protocol is to ensure that well-behaving nodes externalize the same value for a slot in lieu of these ill behaving nodes. We need two things:
#Quorum Safety
#Quorum Liveliness
#Quorum Intersection
	An FBAS enjoys quorum intersection iff two quorums share a node.\\
 	No protocol may guarantee safety if it lacks quorum intersection, since in this case the two quorums may act as independent FBASs. Note that safety may not be guaranteed in the presence of an ill behaving node. Two quorums intersecting at ill behaving nodes allows that node to dispatch diverging statements to each. If the two quorums still intersect after deleting this node, then it may still achieve consensus. As stated in assumptions, it is each nodes responsibility to ensure that quorum intersection is not violated after deleting an ill behaving node b.
##Dispensable Sets
The fault tolerance of a node's slice is understood through the notion of dispensable sets (DSets). Safety and Liveliness of a node outside of a DSet may be guaranteed regardless of the behavior of nodes within the DSet. An FBAS is optimally resilient iff a single DSet contains all the ill-behaving nodes, failed nodes, and conversely every correct node is outside of that DSet.\\
 	Exp: consider a PBFT graph with 3f+1 nodes with a quorum size of 2f+1. Since this may survive at most f failures (i.e., the DSet of ill-behaving nodes is at most |f|), then it is optimal.
###The Stellar Consensus Protocol
The SCP consists of two protocols, the ballot process and the nomination process. Nomination produces candidate values for a slot, and eventually produces the same set of candidate values of every intact node and eventually may combine these candidate values to produce a single composite (or Merkle tree) value for the slot. Nodes have no way of knowing that convergence has been reached, and ill behaving nodes may be able to reset the process a finite number of times. Ballots may be aborted by voting, if nodes agree to externalize a value then the value is broadcast for that slot.
##The Foundation
    Non-Profit organization with two primary goals: (1) Bring hard to reach communities and economies to the global market place and (2) support organic growth of the economy. 
##Initialization
There was one 'root' account with 100,000,000,000 STR (Stellar Coins), which are distributed in 50% for generating new users, 25% for supporting outreach programs in the form of grants, 20% for purchasing bitcoin and ripple users, and 5% for operational costs.
##The Network
The network is a graph of connected servers, users may interface with the network through a "gateway," where they can posts transactions, make deposits, exchange currency, etc.
#Currency Exchange
The currency exchange that SCP offers is an excellent way to bridge economies around the globe. These exchanges work by users with currency A making an "offer" for currency B. When currency B becomes available then the exchange is instantaneous. The best exchange rate is taken, and this could consists of several intermediate exchanges to find a path from A to B.
##The Voting, Agreement, and Ratification Process
Any statement i can be agreed upon by exchanging two sets of messages. These messages are 1) the vote, and then if successful in 1), 2) a confirmation. The final state of after a successful confirmation is called a ratified statement. In affect, a confirmation is a second vote. There are three phases to each vote on statement i: unknown, accepted, and confirmed. Initially, the message status of i is unknown to node v, i could end up true, false, or indeterminate. No two intact nodes may accept contradictory statements, so if v is intact and accepts i, then i cannot be false.
Note that v accepting i, does not make i true. Just because v can accept i does not mean that all intact nodes can, i could be indeterminate for other nodes in V. If v is befouled, then accepting i is meaningless. The second vote addresses both problems in that even if v is befouled, which is unbeknownst to v, the system may enjoy quorum intersection of well behaving nodes. 
#Blocking Sets
 A set with the power to block liveliness of a node v is termed a Blocking-Set. This blocking set contains a bunch of failed nodes by being a member of each one of v's slices. Quorum availability is the lack of a blocking set for all v in V.
#Accepting Statements
	In some situations, there may be contradictory statements in a voting process, if v has ratified one statement another node may still ratify a different one. The key point to avoid a deadlock stuck situation is to note that if v is intact, then no v-blocking set B consists of entirely befouled nodes. If v is intact, at least one member of B must also be who will not lie about accepting statement a; hence a is true and v may accept it.\\
 	Accept: An FBAS node v accepts a statement iff it has never accepted a statement contradicting  and it determines that either
 		1. There is a quorum U st v is a member of U and each member of U either voted for a or claim to accept a; or,
 		2. Each member of a v-blocking set claims to accept a.
Accepting is No Enough!
Safety: If every node is v-blocking for every v then any node can single-handedly convince any other node to accept arbitrary statements. Accepted statements are only safe among intact nodes, the only condition necessary to guarantee safety is quorum intersection of well-behaved nodes, which might hold even in the case that some well behaving n odes are befouled.\\
 	Liveliness:  A limitation of accepted statements is that other intact nodes may not be able to accept them. This requires a way for v to ensure every other intact node can eventually accept a before v can act on a. Once this is true, it is easy to say the system agrees on a.\\
 	
 	This can cause some problems, as we need a way for nodes to eventually overcome ratified statements because the only tool FBAS has to believe a statement strongly enough to rely on it for safety is first hand ratification. The notion of accepting ins introduced, but it provides a weak definition and is limited to intact nodes.
#Statement Confirmation (Ratification)
The limitation of accepted statements is that an intact node may still vote against it. Because that statement was voted against, a means to accept the statement it voted against must be introduced. This means is done through a criterion based on v-blocking sets. These v-block sets are sets that are members of every one of v's slices. This does not mean that the v-blocking sets are not befouled, merely that to drive consensus; v should accept what they do if they unanimously accept a statement.
Irrefutable: A statement a is irrefutable i an FBAS if no intact node can ever vote against it.
 	
 	If an intact node in an FBAS <V,Q> with quorum intersection confirms a statement a then, no matter what transpires, once sufficient messages are delivered and processed, every intact node will accept and confirm a.
 	
 	Neutralization of a stuck ballot is achieved by nodes recovering by agreeing that in view of n slots, that there were fewer than i meaningful slots and moving to a moving t a higher number. This is achieved in a ballot like approach.