---
title: KubeCon 2026
date: 2026-11-12T06:25:00-06:00
tags:
  - Travel
  - Conferences
  - KubeCon
  - Salt Lake City
---

This week, I attended KubeCon in Salt Lake City, Utah. I attend with my friend
[Tyler](https://tbwright.dev/). I don't use Kubernetes at work, nor do I use it
for personal projects, but it's a core technology of the industry. It also gave
me an excuse to go on a trip, and take some much needed time off from work. We
went a few days early and stayed a few extra days at the end, which you can read
about in my post about [Salt Lake City]({{<ref"./slc.md">}}).

The main conference went from Tuesday through Thursday, but on Monday there were
lots of co-located events and workshops. I'm going to describe the various talks
and activities we went to.

## Workshops

- **Building, Scaling and Running Secure Agents on Kubernetes**

  On Monday morning, we attended an AWS workshop called _Building, Scaling and
  Running Secure Agents on Kubernetes_. The workshop was obviously very
  AWS-pilled, but it was quite good. It provided insight into the challenges of
  running agentic workloads in production, as well as some of the techniques
  that can be used to monitor and sandbox AI workloads.

  One of the biggest concepts was adding proxies all around the AI programs so
  that they don't have access to actual credentials. The workshop had us apply
  this concept both for gaining access to Claude via an AI gateway and for
  accessing tools via an MCP gateway.

  In the workshop, I was also introduced to OpenTelemetry, which I was
  previously unaware of. It seems like it's really taken off in the last few
  years and even taken over Loki for open-source logging and tracing, rivalling
  closed-source options like Datadog.

  Of course the workshop also used lots of AWS-y things like Cognito and they
  heavily emphasised a new hardware-isolated sandbox VM product.

  Tyler and I both agreed it was a well-executed workshop. They used cloud IDEs
  which eliminated the majority of environment issues, and they spun up EKS
  clusters for each participant to use during the workshop. Overall, I learned a
  lot, and while I don't know how applicable it will be in the near future, I am
  happy that I attended.

- **Apple Container Meetup**

  After the AWS workshop, we went to a meetup about
  [Apple Container](https://opensource.apple.com/projects/container/). Apple
  Container is a tool for creating and running Linux containers using
  lightweight virtual machines on a Mac. I don't have a Mac, but Tyler does, and
  they had free lunch, so we went. The workshop was not very good. The wifi was
  really bad at the venue, and the workshop necessitated downloading about a
  gigabyte of dependencies to complete a build of a very simple Swift program
  that was being packaged.

## Talks

We went to a lot of talks throughout the conference. I'm going to describe some
of the most memorable ones.

- **Keynotes**

  Each of the three days of the main conference (Tuesday, Wednesday, Thursday),
  there were a few hours of keynote talks in the morning. The keynotes were
  mainly by large companies talking about things they are doing with Kubernetes,
  much of it focused on how they are leveraging or implementing AI. The keynote
  that stands out the most was one about [Modelplane](https://modelplane.ai/)
  which is a control plane for managing AI inference workloads across multiple
  Kubernetes clusters.

- **Skills Are Packages Now**

  On Monday, after the Apple meetup, we went to KubeAuto Day at the planetarium.
  It's a colocated event to the main KubeCon. I wasn't really clear about what
  the point of it was, but there wasn't anything else going on so we went to
  check it out.

  The talk we went to was _Skills are Packages Now_ in which the speaker argued
  that AI skills are effectively packages now. They have dependencies on
  specific model versions and harnesses, and should themselves be versioned. The
  speaker also mentioned Claude Skill Evals for testing which is something I was
  unaware existed.

- **From Traceroute to OTel Traces: Modeling Network Paths with OpenTelemetry**

  On Tuesday, one of the talks we went to was about transforming traceroute
  output into OpenTelemetry traces. For me, learning about OpenTelemetry was the
  real benefit of the talk. I feel like I'm behind on the modern observability
  stacks. I've used things like Prometheus, Grafana, and Loki, but this
  OpenTelemetry thing seems like the more hip thing to use. I'm going to have to
  check it out.

- **Death by a Thousand Patches: How Pod Status Updates Exhaust etcd and What to
  Do About It**

  On Wednesday, we went to a talk about the causes of etcd exhaustion, and how
  to remedy them. It wasn't the best talk. They clearly didn't rehearse the
  timing well enough because they spent almost all their time on the reasons it
  can fill up such as pod state oscillating and explaining how etcd compaction
  works. They spent very little time on mechanisms for preventing and detecting
  etcd exhaustion, and how to deal with it.

- **GPU Observability with eBPF: From Kernel Hooks to Kubernetes Metrics**



- **OTel Blueprints: Prescriptive Patterns for Enterprise Observability**
- **From Citadel to Contract: Migrating a Monolith with 500+ Services to
  Kubernetes**
  - Breaking Change Budget

- **Fast and Furious: OTel Drift**

  fun

## Parties and Events

- **House of Kube**

  On Monday evening, we went over to _House of Kube_ It was hosted by an
  organisation called _Platform Engineering_. I don't really know/care what they
  do, because the party was very lame. To start, it was really difficult to find
  the location, and then we went in and it was very lame. The DJ was not good
  (nobody knew any of the songs), the food was meh, and the alcohol was mid. We
  left after like half an hour wandering around and found a bar to hang out at.

- **Sip and Ship with Octopus Deploy** (wed)

  - hard to get to (downstairs)

- **Postman** (wed)
- **Escape Room** (wed)

  Contributed absolutely nothing, but drank too much alcohol TODO

## Showcase Hall

Throughout the entire conference, the vendor showcase hall was open. The space
was huge!

- food

## Takeaways

- otel
