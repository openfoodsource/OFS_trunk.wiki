This feature will provide access control for ordering cycles so that only certain qualified members (such as institutions) can order on any particular cycle.

An appropriate implementation seems to be use of auth_types to allow access to cycles. This will require a schema change to add an auth_type permission column to the order-cycles table. It is akin to the sites restrictions that limit access to customer (as opposed to member), institution, producer. That particular implementation was a first move away from using "member" for all retail access. Probably it should be revisited to be retail, institution, producer.

Should this (customer or retail?) be an additional field in the auth_types, or is it time to pull that away from auth_types as a different sort of class?