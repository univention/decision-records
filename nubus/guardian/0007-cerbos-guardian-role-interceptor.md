# Map guardianRoles to cerbosRoles in an interceptor in our Cerbos fork

- status: proposed
- supersedes: -
- superseded by: -
- date: 2026-12-03
- author: Marius Meschter
- approval level: low
- coordinated with: Core Team
- source: <https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/303>
- scope: -
- resubmission: -

[[_TOC_]]

## Context and Problem Statement

To support customer-defined guardianRoles that bundle cerbosRoles,
something has to map each guardianRole to its cerbosRoles.
For more background on customer-defined roles,
see [univention#1119](https://git.knut.univention.de/groups/univention/-/work_items/1119).

We want one central, transparent endpoint for the mapping,
instead of every service implementing it itself.

The epic already ruled out mapping in each service or in UDM,
because every service would have to ask UDM before asking Cerbos,
and writing the resolved roles into LDAP,
because they would go stale when a mapping changes.
Cerbos Synapse, the commercial product of the Cerbos maintainers
that runs custom code in front of Cerbos,
is closed source and was not considered.
This ADR decides where in front of the policy evaluation the mapping runs.

The mapping has to modify the principal of a request.
It reads the `guardianRoles` attribute of the principal,
maps each value to its cerbosRoles,
and writes them into `principal.roles`.
It also maps the context that's part of each `guardianRoles` value.

For example, a client sends the following principal
with the guardianRole `my_ouadmin` and a context:

```json
"principal": {
  "id": "anna",
  "roles": [],
  "attr": {
    "guardianRoles": [
      "my_ouadmin&udm:contexts:position=ou=schule1"
    ]
  }
}
```

The mapping defines `my_ouadmin` as follows.
Its format is preliminary and not decided by this ADR.

```json
"guardianRoles": {
  "my_ouadmin": {
    "cerbosRoles": [
      {"name": "udm_ouadmin", "hasContext": true},
      {"name": "umc_ouadmin"}
    ]
  }
}
```

Cerbos then evaluates the following principal:

```json
"principal": {
  "id": "anna",
  "roles": ["udm_ouadmin", "umc_ouadmin"],
  "attr": {
    "guardianRoles": [ … ],
    "context_roles": [
      {"role": "udm_ouadmin", "position": "ou=schule1"}
    ]
  }
}
```

The format of the mapping and how it reaches Cerbos are out of scope for this ADR.

## Decision Drivers

- Operability: How many services have to be built, deployed, secured, and patched,
  in the UCS app and in Nubus for Kubernetes?
- Maintainability: How much code do we have to write and maintain?
  How much work does an update to a new Cerbos release cause?
- Security: Can a client reach Cerbos without its request being mapped?
- Performance: How much latency and CPU time does the mapping add to a request?
- Completeness: Does the mapping apply to HTTP and gRPC and to every decision API?

## Considered Options

- Proxy in front of Cerbos
- Interceptor in our Cerbos fork

## Pros and Cons of the Options

### Proxy in front of Cerbos

This option is a separate service
that runs in its own container in front of Cerbos.
It intercepts the requests, enriches the principal, and passes the requests on to Cerbos.
It offers the most flexibility in deployment, programming language, and code.
It needs no patches to Cerbos.

It also adds the most complexity.
It's another service to secure and another container image to build and patch.
It has to speak HTTP and gRPC, parse the requests,
and follow changes to the Protobuf definitions.
Cerbos also has to run so that clients can reach it only through the proxy.

- Good, because it's the most flexible option and can be written in any language
- Good, because it needs no patches to Cerbos
- Neutral, because both Docker and Kubernetes can prevent clients from bypassing the proxy
- Bad, because it's one more service to run and secure
- Bad, because it's one more container image to build, monitor for security issues, and update
- Bad, because it makes the deployment more complex
- Bad, because it has to speak HTTP and gRPC and follow changes to the Cerbos API
- Bad, because it lowers the throughput by 34 to 42% over gRPC and by up to 16% over HTTP ([measured](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/303#note_860824))

### Interceptor in our Cerbos fork

This option adds a small gRPC interceptor to the interceptor chain of Cerbos.
The patch to Cerbos itself is 13 lines that we maintain in our fork.
The rest of the logic is in our own Go module in the Guardian repository.
The module receives the request, reads the guardianRoles,
and adds the mapped cerbosRoles to the principal.

It has to be a patch,
because Cerbos has no way to modify incoming requests
other than [Cerbos Synapse](https://www.cerbos.dev/product-cerbos-synapse).
The Cerbos maintainers most likely won't accept a way to add gRPC interceptors,
because it competes with their commercial Synapse product.

- Good, because it covers HTTP and gRPC without extra code
- Good, because we don't need to run a separate service
- Good, because every request passes the interceptor, so the mapping can't be bypassed
- Good, because it adds no measurable overhead: within ±2% of plain Cerbos ([measured](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/303#note_860824)),
  and the mapping takes 0.1% to 4% of a request's CPU time ([measured](https://git.knut.univention.de/univention/dev/internal/team-nubus/-/blob/main/presentations/2026-12-07-spike-303-guardian-role-mapping/perf/results.md))
- Neutral, because Univention already maintains patches for many upstream projects
- Neutral, because we have to write the interceptor in Go
- Bad, because the Cerbos maintainers most likely won't accept the patch upstream

## Decision Outcome

Chosen option: "Interceptor in our Cerbos fork", because
it needs no separate service and can't be bypassed,
and it adds the least overhead to a request.
We most likely have to maintain Cerbos patches anyway because of the LDAP functions,
and the fork setup from [guardian#304](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/304)
makes maintaining a patch cheap.

### Consequences

- Good, because there's no additional service to run
- Good, because the decision log shows the `guardianRoles` next to the mapped cerbosRoles
- Bad, because we have to keep maintaining Cerbos patches

### Risks

- When implementing the decision, a small risk exists
  that Cerbos changes its interceptor chain and we have to move our interceptor.
- When implementing the decision, a medium risk exists
  that Cerbos adds an API with a differently structured principal, as it did with AuthZEN.
  The interceptor doesn't map the requests of such an API, and nothing reports it.
  Our tests only catch new requests in the main Cerbos API.

### Confirmation

The `test-rolemapper` job in the Guardian pipeline runs the tests of the rolemapper module
and sends requests to the built Cerbos.
If Cerbos doesn't load the interceptor, the job fails.

## More Information

- [guardian#303](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/303):
  the spike, with [the first comparison of proxy and interceptor](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/303#note_860824)
- [guardian!451](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/merge_requests/451):
  the prototype of the interceptor
- [cerbos!3](https://git.knut.univention.de/univention/dev/projects/authorization-engine/cerbos/-/merge_requests/3):
  the first prototypes of both options
- [univention#1119](https://git.knut.univention.de/groups/univention/-/work_items/1119):
  customer-defined roles, the epic this ADR belongs to
- [guardian#302](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/302):
  the mapping rules and how the mapping reaches Cerbos
- [ucs#3821](https://git.knut.univention.de/univention/dev/ucs/-/work_items/3821):
  the guardianRole object in UDM
- [guardian#304](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/work_items/304):
  the fork setup that maintains our Cerbos patches
- [ADR 0006](0006-switch-pdp-from-opa-to-cerbos.md):
  the switch from OPA to Cerbos
- [cerbos/cerbos#3210](https://github.com/cerbos/cerbos/issues/3210):
  where the Cerbos maintainers point to Cerbos Synapse
  for running custom code before a request reaches the PDP

This ADR is human written,
and LLM edited.
