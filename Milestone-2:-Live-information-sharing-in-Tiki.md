# Analysis
The initial work conducted for this milestone has focussed on both identifying a suitable real-world use case that expresses a current need for Tiki _and_ advancing our understanding of systems federation in alignment with Milestone 1.  There have been several iterations of possible use cases and associated user stories and requirements in quick succession, but these have coalesced on one that satisfies both these criteria.

## Use case
EvoluData has a public-facing Tiki instance in which Tasks are created and tracked. There is an associated internal Tiki instance used for Task-Tracking as well.  Public Tasks (which are common to both) are synchronised between them periodically.  Additionally, there is another Tiki instance used by an EvoluData customer, with matching Tasks.  Information relating to common tasks is also synchronised to that from time to time.  These common tasks are ultimately replicated to GitLab - although this will remain asynchronous, rather than live (hence is out of scope for Milestone 2).  Task synchronisation between the three Tiki instances needs to be improved, which would be achieved by making this live using **m-ld**.

## Description of interactions
The headline characteristic of the interactions between these instance of Tiki is that synchronisation is one-way, with the Public instance being the source of truth.  This could change in future, but this starting point bounds the scope (and consequent complexity) of the work required for Milestone 2.  This is nevertheless consistent with the notion of Federation in this project's context, since it allows each Tiki instance to remain sovereign, though connected to the two others.  There are security implications to this, elaborated below.

## Technical requirements
These have been deduced from detailed discussion of the interaction between the different Tiki instances above, including both Tiki and m-ld components.

## Security requirements
Several types of security requirement have emerged from the discussions, including fine-grained read permissions on m-ld domains containing Task data; enforcement of those permissions in connected Tiki instances; and avoidance of tight coupling between Tiki instances by mapping user identities.