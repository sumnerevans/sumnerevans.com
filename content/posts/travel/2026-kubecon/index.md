---
title: KubeCon 2026
date: 2026-11-12T06:25:00-06:00
tags:
  - Travel
  - Conferences
  - KubeCon
  - Salt Lake City
image: images/postman.jpg
---

This week, I attended KubeCon in Salt Lake City, Utah. I went with my friend
[Tyler](https://tbwright.dev/). I don't use Kubernetes at work, nor do I use it
for personal projects, but it's a core technology of the industry. It also gave
me an excuse to go on a trip and take some much-needed time off from work.

![](./images/sponsors.jpg)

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

  Of course, the workshop also used lots of AWS-y things like Cognito and they
  heavily emphasised a new hardware-isolated sandbox VM product.

  Tyler and I both agreed it was a well-executed workshop. They used cloud IDEs
  which eliminated the majority of environment issues, and they spun up EKS
  clusters for each participant to use during the workshop. Overall, I learned a
  lot, and while I don't know how applicable it will be in the near future, I am
  happy that I attended.

- **Apple Container Workshop**

  After the AWS workshop, we went to a workshop about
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
  that stands out the most was one about [Modelplane](https://modelplane.ai/),
  which is a control plane for managing AI inference workloads across multiple
  Kubernetes clusters.

- **Skills Are Packages Now**

  On Monday, after the Apple Container workshop, we went to KubeAuto Day at the
  planetarium. It's an event co-located with the main KubeCon. I wasn't really
  clear about what the point of it was, but there wasn't anything else going on
  so we went to check it out.

  The talk we went to was _Skills Are Packages Now_, in which the speaker argued
  that AI skills are effectively packages now. They have dependencies on
  specific model versions and harnesses, and should themselves be versioned. The
  speaker also mentioned Claude Skill Evals for testing, which is something I
  was unaware existed.

- **From Traceroute to OTel Traces: Modeling Network Paths with OpenTelemetry**

  On Tuesday, one of the talks we went to was about transforming traceroute
  output into OpenTelemetry traces. For me, learning about OpenTelemetry was the
  real benefit of the talk. I feel like I'm behind on the modern observability
  stacks. I've used things like Prometheus, Grafana, and Loki, but OpenTelemetry
  seems like the more hip thing to use. I'm going to have to check it out.

- **Death by a Thousand Patches: How Pod Status Updates Exhaust etcd and What to
  Do About It**

  On Wednesday, we went to a talk about the causes of etcd exhaustion, and how
  to remedy them. It wasn't the best talk. They clearly didn't rehearse the
  timing well enough because they spent almost all their time on the reasons it
  can fill up, such as pod state oscillating, and explaining how etcd compaction
  works. They spent very little time on mechanisms for preventing and detecting
  etcd exhaustion, and how to deal with it.

- **From Citadel to Contract: Migrating a Monolith with 500+ Services to
  Kubernetes**

  On Thursday, we attended a talk by a Cisco engineer about her experience
  migrating a monolith to a microservice architecture. The most important
  concept that the speaker talked about was a _Breaking Change Budget_: a budget
  of how much the platform/architecture team can make breaking changes for their
  users (the other teams at the company). This budget can be earned by solving
  problems for the other teams such as reducing deployment toil, enabling
  previously impossible/difficult use-cases, etc. Then, when you make the
  breaking change, you will have to spend that budget. The teams will be more
  willing to accept breaking changes when they understand that the change is
  required to solve their specific problems.

- **Fast and Furious: OTel Drift**

  For the last talk of the day on Thursday, we went to a talk where a woman had
  added OpenTelemetry metrics to her RC car. It was a fun talk, and honestly I
  was mainly paying attention to the little car her helper was driving around
  the room for the talk.

## Parties and Events

- **House of Kube**

  On Monday evening, we went over to _House of Kube_. It was hosted by an
  organisation called _Platform Engineering_. I don't really know/care what they
  do, because the party was very lame. To start, it was really difficult to find
  the location, and then we went in and the vibes were quite poor. The DJ was
  not good (nobody knew any of the songs), the food was meh, and the alcohol was
  mid. We left after like half an hour wandering around and found a bar to hang
  out at.

- **Sip and Ship with Octopus Deploy**

  On Wednesday, there was an event at a cocktail bar hosted by Octopus Deploy.
  Getting to it was difficult because it was downstairs. Tyler had injured his
  foot a few days before the conference and was on a knee scooter, so I had to
  carry the scooter down the stairs and he had to hop all the way down. The hors
  d'oeuvres and drinks were really good, though.

- **Postman**

  We then headed over to another event at a rooftop bar hosted by Postman. The
  food and drinks weren't as good as at the Octopus Deploy party, but we got a
  picture with the Postman mascot!

  ![Picture of Tyler and me with the Postman mascot](./images/postman.jpg)

- **Escape Room**

  After the Postman event, we went over to an escape room experience where there
  were multiple rooms and you had to use Kubernetes knowledge to get from one
  room to the next. Each room had progressively better snacks and alcohol.

  Tyler and I found a couple other guys to make a team of four. Within about
  five minutes of entering, they disappeared to the bar and we lost track of
  them and never saw them again, so it was just us.

  Unfortunately, the cluster provisioning service was totally busted for the
  majority of the event. By the time they got it up, I was way too inebriated to
  be helpful (not that I would have been helpful anyway because of my lack of
  actual Kubernetes knowledge). Tyler ended up just soloing the entire "escape"
  and somehow, he won second place!

## Showcase Hall

Throughout the entire conference, the vendor showcase hall was open. The space
was huge!

There were probably twenty enormous displays from companies like Amazon and
Microsoft, and then another hundred smaller ones for second-tier companies.

On Tuesday, we ended up spending most of the afternoon walking around talking to
vendors and taking their swag.

![This was just a small fraction of the enormous company booths](./images/showcase.jpg)

The showcase hall was also where the lunch was served every day. Considering it
was Sodexo food, it was pretty good. There were also lots of snacks and soft
drinks around the showcase hall, so we never went hungry or thirsty.

## Takeaways

I quite enjoyed the conference. Some of the talks were quite good and I learned
about lots of interesting technology that I had little experience with or had
never even heard of, such as OpenTelemetry. The showcase hall was quite
extravagant and the side-events were fun as well. The conference food was good,
and the venue was nice.

Of course, the biggest theme was AI. I think every single talk and vendor booth
we went to mentioned it in some way. AI is transformational, but I think that
it's going to take a long time to propagate the efficiencies through the tech
industry, and even longer to propagate through the rest of the economy. Even the
most technical people are still trying to learn how to use it effectively, as
demonstrated by the variety of ways people were leveraging it.

I think that the things I learned about at the conference were valuable because
the architecture team at my company is currently in the process of rewriting our
entire product and I've been told the rewrite will run on Kubernetes. I'm
definitely dubious of rewrites (maybe AI changes the calculus here), but at
least they chose a reasonable stack to move to (we are currently on Windows
Server). And maybe knowing a bit about Kubernetes will help me operate
effectively in the rewritten application.
