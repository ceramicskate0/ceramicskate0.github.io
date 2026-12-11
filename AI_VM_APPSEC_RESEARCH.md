# An update on my Vibe coding research, AI research, and AI Pentesting research with open source LLM and software that everyone can do today (with no BS)

Since almost no one is talking about actual work on VM, Pentesting, hacking with opensource AI (and yes im gonna call it AI nothing else ;) as well as building their own harnesses, agents, etc. 
The BOT WARS have already started (vs begun)! Full disclosure no frontier models are used here for anything in the system itself, but could if chosen to do so, be used in a popular web app testing software intigration/extension that will sync the app to this system. This can plugin to frontier models with a another MCP extension or even that products own AI offering. The idea of plugin everywhere, gather everything, send it to the system, and get the best testing outcomes.
Also frontier models did get used in the coding because it was fail fast (and fail they did over and over for some time) to build this theoretical system. I can neither confirm or deny being the sole developer of such a system that may or may not be over 2 years old as of date of this theoretical thought exercise research described below. This is just a solo brain storm in a sense. 

So here we go.....

Oh also, from now on when I use AI or some simlar word it is safe to assume the phrase to mean open source AI.

----------------------------------------------------------------

# From Scans to AI Security Workflows

Security teams say they do not need more raw output. They needed a better way to turn scattered signals into actionable evidence. At least so they say. In Vuln Management this is as true as it is in the SOC world and more to the point its also true for an AI doing a web app pentest.

This thought research explores a platform designed for this exact problem. It should not treat testing as a one-pass checklist or a brute-force sweep. 
In this thinking research, its framed as a workflow: discovery, reasoning, validation, and operational oversight all working together inside a structured environment built for real application security work.

At a glance, a system could be imagined as a modern web-based security platform: a dashboard for assets and findings, live scan progress, policy controls, and an engine capable of orchestrating a large amount of reconnaissance and validation logic. Maybe throw in reporting....because....reporting, you need it for well other stuff also. AI stuff mostly. But the AI will need all the datas to get this 'black box test into a white box assessment' tm. Source, runtime, history, params, uri's, headers, banners, ports, domains, ssl/tls, and EVERYTHING. Just to have a shot at doing as well as a novice pentester. If it is to be unguided it must be as such.  

I guess BLUF here is that with AI testing its not a 1 and done its more a learning journey for the agent than a test of signatures. 
Think n'ary tree logic with time constraints. 

## Designing for the reality of modern app testing, AI, and MFA

Most scanners were built around a familiar pattern: find targets (or be given), run checks, collect output, and report results. That approach was useful for breadth and for them, but it was weak at judgment and doesnt fit how AI actually works. A real AI security workflow was not just about volume. It was about deciding which paths mattered, which signals were trustworthy, and which results deserved follow-up. Learning from success and failure. 

Modern applications hid their surfaces in ways that broke simple workflows: dynamic routes, session-based logic, auth flows, parameterized APIs, client side code, and security controls that could create misleading responses. When a platform was built to handle that reality, the key challenge became triage and validation rather than raw detection of vuln alone.

This also mattered when apps were fully deployed behind 2FA and multi-step login flows. Ill bet your DAST scanner is broken here... :) An AI scanner may not always be...just saying...A platform that could automate application testing in those environments had to understand how user identity, challenge flows, and session state were established—not just how to fire requests at an endpoint. Real automation had to account for MFA, step-up auth, and the secure handoff of session state before the scan could produce meaningful results. Obviousley this depends on a very important detail...what type of mfa are u using :) hint hint.

This was where the architecture mattered. In this conceptual design, the system separated the operational layer from the execution layer, allowing the platform to coordinate multiple phases of testing without collapsing everything into one undifferentiated process.

## Automated AI scans with 2FA/MFA

The strongest security testing platforms dont (or shouldnt) stop at “happy path” testing. Or im sorry if this is you...unauth testing. They also have to work when an application was protected by real-world authentication controls, especially 2FA/MFA. In the research, that meant the system would need to capture and maintain (only when it needed it) the right auth context, handle lockouts sensibly, and continue the scan without breaking the user experience or invalidating the target’s protections.

That was the difference between a older scanner's and this research's workflow. A true automation layer could be imagined as handling login-driven surfaces, challenge-based flows, and protected application states, then continuing with discovery and validation where the user had explicitly authorized the test. This was especially relevant when the application was fully deployed with 2FA enabled and the testing had to reflect the same conditions a legitimate pentester would encounter. 

The research's result should be a scan engine that could move from login to authenticated app testing and deep validation, all while respecting the target’s access controls and avoiding blind probes that created noise instead of signal (think, pray and spray FP's). Allowing for auth scans even on a schedule with MFA and maintain a authentication context in the scan for things like...dynamic priv esc testing etc (think isadmin=true or hijacking, or replays, or even lets say maybe the use of a headless browser etc)... Now there may be some other people research out there on this topic and specifically the use of a little known lib that allows for this but right now i simply cant recall...

## An execution model built for long-running analysis

A pentest was rarely a single action. It opften times begins with discovery, proceeded through targeted testing, and then entered a validation stage before any output was treated as a confident finding. Each step needed different evidence, different constraints, and different decision logic.

A good interface could make that lifecycle visible. A user could see scan state, target reachability, live progress, and the current testing phase in a way that supported operational awareness rather than blind execution. This was essential when a test might span several classes of findings, multiple attack surfaces, and iterative analysis loops.

A scan progress view would not just a status panel. It would be a visible expression of the platform’s design philosophy: security work was a sequence of decisions under uncertainty, and those decisions needed to be traceable.

## Discovery that adapted instead of repeating itself

A common failure mode in testing systems was stale discovery: the same paths were revisited, the same surface was re-scanned, and new areas remained invisible because the system was relying on a fixed sequence. This theoretical platform could avoid that problem by making discovery adaptive. ollama show qwen2.5-coder:8b


Instead of following a narrow static playbook, this system could evaluate the target environment and the signals it had already observed. It could ingest traffic patterns, inspect parameters, follow likely application paths, and decide which areas should be explored next. In practical terms, discovery became a form of reasoning rather than a hardcoded workflow.

That mattered because modern attack surfaces were rarely static. They shifted with auth state, API behavior, dynamic content, and infrastructure controls. The right system was one that could react to what it learned rather than repeating the same checks on the same routes.

## AI as an tester, not a wildcard

This research effort could use AI in a way that was much more grounded than the common “fully autonomous scanner” trope. It did not simply let a model run free across a target. Instead, it used model-driven reasoning inside a controlled testing system with guardrails for scope, validation, and evidence.

This was a critical distinction. AI was most valuable when it augmented the analyst’s judgment rather than replacing the boundaries of the system itself. The platform asked the model to reason about the current target context, identify likely vulnerability classes, and decide which signals deserved attention.

That reasoning was then structured around bug-class decomposition. Rather than asking the model to make broad, shallow conclusions across every type of issue at once, it narrowed the task to focused classes and then evaluated the results in context.

The AI pipeline was not just a feature; it was a disciplined workflow for decomposing complexity into manageable reasoning units.

## Applied AI features: retrieval, skills, and iterative review

The research AI workflow was more than a prompt followed by an unchecked answer. It combined retrieval-augmented context, task-specific skills, structured model calls, and deterministic gates. These roles were distinct: retrieval supplied evidence to a model; the primary model reasoned over it; and, for selected decisions, a judge model critiqued the result. RAG was therefore a context-building pattern, not a separate model that had been trained on scan data.

Retrieval changed with the stage of the scan. Reconnaissance could draw on validated findings for the current host, including previously affected paths, parameter names, vulnerability categories, and technology clues. Attack planning could include prior findings on target hosts, finding templates, and findings on sibling assets sharing a correlation ID. During tool-output analysis and validation, the system could retrieve findings associated with the target and add that context to the prompt. The database-backed results were bounded before prompt injection, keeping context relevant and limiting how much historical material the model had to process. The purpose was not to repeat old tests blindly, but to help the model prioritize, correlate, and assess new evidence against what was already known.

The retrieval step also paired with trigger-matched skills. The platform compared target signals such as URL, method, parameters, headers, and content type with enabled skill triggers, then supplied matching methodology for the relevant phase. A target with signals associated with a particular vulnerability class could therefore receive focused guidance, while the AI prompts stayed task-specific rather than becoming one oversized instruction. The project also kept editable prompt templates for reconnaissance planning and output parsing, focused attack planning, tool-output analysis, finding validation, passive traffic review, static-file analysis, progress decisions, and post-scan recommendations.

The judge workflow was a second model role, not a magical source of truth. For reconnaissance and attack plans, the primary model proposed a plan; a judge model reviewed it for gaps, redundant actions, and relevance, then returned a structured critique and quality score. If refinement was warranted, that critique went back to the primary model, which revised the plan. The same pattern could challenge a positive finding validation: a judge looked for alternative interpretations, weak evidence, false positives, or miscalibrated severity. The judge could be configured separately, including a distinct model and endpoint, but its verdict still remained model output subject to the harness’s workflow controls.

Those deterministic controls mattered as much as the additional model call. Proposed actions were checked against the registered plugin schemas before execution, so a hallucinated or unavailable tool could be discarded. Finding validation separately asked for a true-positive decision, reasoning, severity calibration, classification, and remediation; only positive validations entered the additional critique path. In this design, the judge improved scrutiny, while schema validation and evidence requirements constrained what the system could actually do or report.

Other LLM workflows handled different kinds of evidence and decisions. Passive traffic review first examined HTTP parts to identify issues that could already be supported and select URLs whose bodies warranted deeper inspection; a second pass analyzed full request/response pairs. Static-file analysis looks for issues in supplied file content and could extract discovered URLs. Tool-output analysis summarized results into findings and possible follow-up actions, while a progress assessment weighed completed work, findings, remaining time, and uncovered areas to recommend whether another round made sense. After a scan, a separate recommendation task summarized human follow-up. These were narrow, typed jobs with expected JSON outputs, not one agent improvising every part of the assessment.

Finally, the inference layer supported configured local model-serving endpoints, least-connections routing, health checks, retry/failover, and a separately configurable judge model or endpoint. This made it possible to treat the primary and judge roles as replaceable model choices while keeping retrieval, prompts, evidence, and safety checks in the harness. The notable design was not that one model did everything; it was that different LLM workflows could cooperate over shared context, and none of their suggestions bypassed the surrounding validation and execution rules.
This was getting close to what is now called a swarm IMO.

## Validation was the trust layer

The most important part of a security product was not the number of potential findings. It was the trustworthiness of the final output.

In the research design, validation was treated as a first in class step in the workflow. Raw observations were not immediately turned into user facing findings. Instead, they would be assessed for exploitability, evidence quality, and relevance to the actual target behavior. This would reduce noise and keep the analytic backlog focused on issues that were meaningful.

In other words, the system was designed to answer the right question: not “Did the scanner produce something that looked suspicious?” but “Did we have enough evidence to say this was a credible, actionable result?”

That discipline was what turned automated security testing from a volume generator into a decision support system.

## AI asset-risk scoring and vulnerability management

Finding severity and asset risk answered different questions. Severity described the impact of an individual issue; asset risk estimated the broader likelihood of compromise across an asset’s observed attack surface and accumulated findings. The scoring workflow assembled a compact profile for each asset: target count and tested status, methods, response classes, content types and parameters, technology and version signals, relevant headers and WAF/CDN observations, plus finding severity, validation, status, CWE, OWASP category, and source-tool summaries.

A primary model should propose a 0–100 risk score with a short rationale and an indication of whether the evidence was sufficient. A separately configurable judge model then reviewed that proposal against the same asset context and could confirm or adjust the score. This was not simply two scores averaged together: the judge returned an agreement decision, and the workflow selected either the primary proposal or the judge’s correction. The resulting rationale and evidence-sufficiency state were stored alongside the score so that a ranking could be inspected rather than treated as an unexplained number.

The model’s uncertainty was also checked against objective signals. A validated finding, a high or critical-severity issue, or a sufficiently broad set of targets and technology signals could count as evidence that the asset was assessable. If the model still marked the evidence insufficient despite those signals, the deterministic gate cleared that state. If evidence genuinely remained insufficient, the system applied a conservative score floor instead of presenting missing data as reassurance. The score therefore functioned as a prioritization aid, not as proof that an asset was compromised or safe.

This score could stay current as the vulnerability record changed. New findings triggered a non-blocking rescore; changes to severity, status, or asset association could also trigger rescoring. The scanner refreshed scores after scan activity, and a background task recalculated them daily. That connected the finding lifecycle to asset-level prioritization: validating or remediating an issue could alter the risk picture used to decide what deserved attention next.

AI also supports the finding lifecycle itself. A validation workflow assessed evidence, adjusted severity where warranted, and produced reasoning, CWE/OWASP classification, and remediation guidance. Findings that could not be confidently confirmed or rejected could be marked for operator review, while confirmed records retained their supporting evidence and could be tracked through open or remediated status. In a 'possible' design, AI could help turn scan output into triage-ready vulnerability records; it should not silently perform remediation or replace an analyst’s decision.

An asset-level view complements the broader vulnerability-management integrations described below. The platform should prioritize its own inventory using risk scores and evidence-backed findings, while ticketing or enterprise reporting handoffs remained integration points for the surrounding security program rather than something the score itself provided.

## Security controls were part of the design, not a sidecar

A security platform was itself a sensitive environment. It dealt with credentials, execution state, audit records, setting changes, scan results, and operational data that had to be protected carefully.

Because of that, the platform included strong controls around authentication, session handling, rate limiting, concurrency, and auditability. This was not incidental. It was foundational for any serious workflow that interacted with live targets and sensitive evidence.

The hardening layer was visible in the platform architecture and in the supporting design decisions. The system was built to protect both the target and the testing environment from accidental overreach, misuse, or operational drift.

The assumed compromised in part would be major shift from other tooling. There was even the assumed that a possibility would happen where a part or parts of the entire segmented tool would be sacrificed to save the larger tool if needed.

## A plugin model gives the platform real flexibility

No single security workflow fit every application. Different targets required different layers of reconnaissance, different tool combinations, and different forms of validation. That was why the platform used a plugin architecture rather than a rigid, monolithic execution path.

This way, specialized capabilities could be added without breaking the operational flow. Recon tasks, validation logic, policy checks, and execution helpers stayed consistent while the toolset remained extensible. It gave the platform room to evolve as the environment and testing requirements evolved.

## Burp-aware interoperability was part of the workflow

The idea also contained a clear Burp integration layer, and that was one of the strongest signs of how the platform was meant to fit into real security operations. The codebase and planning notes pointed to Burp-style target trees, proxy-history access, and a bidirectional sync model that could move assets, findings, and discovered URLs between systems instead of forcing everything into a single closed loop.

That mattered because teams rarely worked in one tool from start to finish. Discovery often started in an intercepting proxy, validation often happened in a scanner workflow, and reporting often landed in a tool the team already used every day. A practical platform had to be able to carry context across those boundaries without losing fidelity. The Burp-related work in this project reflected that goal: token-based handoff, extension-friendly integration, and a design that kept the analyst in the flow while the platform synchronized the underlying evidence.

This was not just compatibility for its own sake. It was a signal that the platform was built around workflow continuity. Whether a target was discovered through a scan, imported from a proxy session, or surfaced in a Burp-style site map, the system was designed to preserve the same operational context and treat findings as part of a larger, traceable process.

## Data Uploads were a core part of the workflow

A mature testing platform was not limited to one input mode. It needed to accept the formats teams already had in circulation and turn them into actionable scope quickly. In this project, that capability was built directly into the workflow: bulk asset uploads for inventory onboarding, structured API collection imports for service-level testing, and plugin file uploads for extending detection logic without rewriting the platform itself.

That flexibility mattered because most real environments did not begin with a clean slate. Teams had target lists in spreadsheets, endpoint definitions in exported collections, and custom tooling that had to be integrated carefully. By supporting those pathways directly, the platform reduced startup friction and let operators move from imported context to active testing in a more natural flow.

The same pattern appeared in the plugin model. Custom scripts could be uploaded and loaded into the operational environment, which meant additional probes, checks, and execution helpers could be added without breaking the rest of the system. This made the platform more adaptable, but it also kept the upload path controlled by policy, validation, and auditability.

The big design takeaway was simple: the platform treated incoming data as part of the security workflow, not as a disconnected side channel. Every import path fed into a larger system of scope management, validation, and evidence handling.

## Integration with vulnerability management and reporting

A research-oriented platform like this also had to think beyond the scan itself. Finding a problem was only part of the work; the system also had to hand results to the operational processes that already existed inside a security program. In the conceptual design, findings could be exported into structured reporting, tracked against assets and owners, and mapped into vulnerability management workflows so that the evidence was not trapped inside a single dashboard.

That integration mattered because security work lived across several tools. A vulnerability tracker might own ticket lifecycle, a reporting workflow might own stakeholder communication, and the scanning platform might own evidence collection, validation, and context-building. A single system that could not talk to those surrounding tools would be limited in practice. The stronger design was one that treated reporting as a downstream process: findings were normalized, enriched with context, and then sent onward in a form that could be triaged, assigned, and tracked without loss of meaning.

This was especially important for real organizations, where a security signal only became useful after it had been translated into ownership, remediation, and status tracking. The proposed architecture therefore treated vulnerability management integration as a core requirement rather than a final afterthought. A platform that generated evidence but could not feed a realistic remediation process would remain interesting in theory and weak in operation.

This was also where the project’s integrations became especially important. The system was not framed as an isolated scanner. It was imagined as part of a broader tooling stack that included proxy workflows, asset import pipelines, plugin execution, and downstream reporting and remediation systems. That meant the platform had to support real interoperability rather than only local analysis. Burp sessions, imported assets, scanned endpoints, and validated findings all had to flow through a shared operational model so that the platform could act as a connector between discovery, testing, and governance instead of a closed loop with no handoff.

In that sense, the integrations were not simply technical conveniences. They were part of the research premise itself: if a platform could connect with the tools analysts already depended on, then it could support a more realistic security process from reconnaissance to remediation and reporting.

## The user experience mattered as much as the engine

A strong platform was not only technically capable; it was operationally clear. The dashboard, settings surfaces, and scan views all reflected a principle that was easy to overlook in security tooling: users needed context, not just data.

The platform exposed a working picture of the environment: where the assets were, what was being tested, what had already been observed, and what was still pending. This mattered because security work was collaborative and time-sensitive. Analysts needed a reliable picture of the overall workflow, not a stream of disconnected events.

The settings and operational surfaces also emphasized control and governance. Security platforms needed to be configurable, explainable, and auditable. Otherwise, they created more uncertainty than they removed.

## A more mature model for security tooling

The most compelling part of this platform could be that it did not pretend that automation alone was enough. It acknowledged the real challenge of security work: not just finding vulnerabilities, but turning uncertain observations into disciplined results.

That was why the system combined:

- adaptive discovery
- AI-assisted reasoning
- attack-surface decomposition
- validation before persistence
- operational transparency
- hardening and governance
- plugin-based extensibility
- MFA-aware authenticated scan execution

These were the ingredients of a testing platform that could keep up with real project complexity without sacrificing confidence.

## The shared data model at the heart of the system

The most important architectural idea in this research was not the AI model itself, but the common data model that connected all of the moving parts. Discovery, validation, auth state, plugin output, evidence, and reporting all had to share a common language if the system was to work as a coherent security workflow rather than a collection of disconnected tools.

That common model gave the AI layer something grounded to reason over. Instead of asking a model to interpret vague or fragmented observations, the system could pass it structured context: asset metadata, endpoint relationships, authentication state, observed behaviors, validation history, and prior findings. This made AI more useful because it was reasoning from a consistent representation of the target rather than from raw, unnormalized output.

In practice, that meant the platform could treat security work as a graph of relationships rather than a flat list of events. A target, an auth state, a discovered endpoint, a validation result, and a reported issue all belonged to the same analytical structure. The AI could then reason across that structure intelligently, identifying patterns and dependencies without losing the audit trail that made the final output credible.

This was the real value of the shared data model. It gave the AI a context that was both rich enough for judgment and disciplined enough for validation. The result was a workflow where intelligence did not live in the model alone, but in the way the platform organized and connected evidence across the entire system.

## API-first design as the integration layer

Underlying all of these flows was an API-first design philosophy. In the conceptual model, the platform was not built as a single monolithic interface but as a set of services meant to be called, composed, and integrated from outside the application itself. That design decision mattered because a serious security workflow rarely lived in one UI or one process. It extended across internal tooling, automation pipelines, asset inventories, proxies, validation systems, and downstream reporting stacks.

A well-structured API made that possible. It allowed scan jobs to be triggered programmatically, asset metadata to be imported or synchronized, findings to be exported in machine-readable form, and operational state to be passed between systems without losing context. This was the connective tissue that let the project behave like an integration layer rather than a standalone dashboard. The API was not just a convenience for developers; it was how the system could participate in a larger, ongoing security ecosystem.

That API-first posture also mattered for the AI workflow. The model could work against a structured interface rather than a brittle UI scraping layer, which meant the platform could expose the same information to automation, reporting, validation, and reasoning in a consistent way. In other words, the API made the system composable, and the composability made the AI more reliable because it had access to normalized operational state instead of fragmented or presentation-specific data.

The broader implication was that the platform was designed to be connected from the beginning. It was not trying to replace every tool in the security stack; it was trying to provide the backbone on which those tools could interoperate more intelligently.

## The H@rn3ss

At the center of this conceptual system was the harness: the execution layer that coordinated browser activity, validation, plugin logic, and AI reasoning into a single operating model. In the research framing, the harness was not just a runner for a few scripts; it was a reusable framework for turning abstract testing workflows into repeatable, observable security operations.

That was the point of the harness. It gave the system a place to manage state, queue tasks, keep track of evidence, and normalize the results of many different kinds of interactions. A browser automation session, a plugin probe, an auth flow, a WAF challenge response, or a validation check might all appear in different forms, but the harness treated them as parts of the same operating pipeline. This was what made the platform feel like a real system rather than a collection of ad hoc scripts.

The harness also mattered because modern security work often required mixed execution patterns. Some tasks ran in lightweight HTTP flows, others depended on browser-level interaction, and some required deeper model reasoning once enough context had been gathered. The harness served as the unifying layer that allowed those modes to coexist within a single workflow. It knew the current state of the target, the current phase of analysis, the active auth context, and the evidence that had already been accepted or rejected.

In practical terms, the harness was the mechanism that made the platform scalable. It let the project apply a consistent runtime model to a broad variety of tasks: discovery, login flows, authenticated crawling, validation, content inspection, and reporting. The result was a design that could expand without collapsing into one giant monolithic process. It could add more workers, support more plugins, and adapt to different app behaviors while preserving operational continuity.

The harness also acted as the system’s operational boundary. It managed session state, execution context, authentication windows, plugin invocations, queued work, and artifact capture so that each step in the workflow could be observed and audited. In a research model, this was critical: intelligence only became trustworthy when it was tied to a concrete sequence of actions and evidence. A harness provided that traceability.

In that sense, the harness was not just the engine of automation. It was the framework that made the platform reusable. A security workflow could be described as a set of tasks, states, and transitions, and the harness was the abstraction that turned those descriptions into a running system. That made the project more than a one-off scanner. It made it resemble a reusable testing substrate for complex, stateful web environments.

That was the real value of the harness: it could turn a set of tools into a system that could be reasoned about, orchestrated, and extended over time.

## Why the harness worked with any LLM

The harness also created a clean abstraction boundary for model selection. Rather than hard-wiring the system to one vendor or one model family, the research treated the LLM as a pluggable execution component. The harness exposed a common interface for prompting, context assembly, structured output, and validation, while the implementation behind that interface could vary by model provider or deployment model.

That mattered because different models had different strengths. Some were better at summarizing large context windows, others at classification, and others at reasoning over a target’s state transitions. Rather than locking the system into a single model, the harness allowed the platform to route requests through whichever model best fit the current task: triage, log analysis, validation, or follow-up reasoning. The surrounding workflow remained the same even when the underlying model changed.

This design also improved portability. The platform could use a local model in one environment, a hosted model in another, or a different provider entirely, without redesigning the entire orchestration model. The harness preserved the same structured data model, the same task abstractions, and the same validation boundaries. In effect, the LLM became a replaceable execution engine inside a broader system, rather than the system itself.

That was the real architectural advantage: the harness made the AI layer flexible, swappable, and governed by the same evidence and workflow rules as every other part of the platform.

## Scaling the design: headless browsers, image processing, and orchestration

The scalability story behind this research was not just about “more servers.” It was about how the platform could distribute work across the phases of security testing without turning the system into a brittle, serial process. In the conceptual design, large-scale app testing depended on a mix of browser automation, structured capture, and a modular execution model that could fan out work across many targets and tasks.

Headless browsers were central to that vision. They allowed the system to emulate realistic user journeys: logging in, navigating authenticated surfaces, drilling into dynamic content, and capturing the behaviors of modern applications that no longer exposed their logic cleanly in static HTML. This was especially important for applications that relied on JavaScript-heavy interfaces, single-page navigation, and hidden state transitions. By operating at browser level instead of only at raw HTTP level, the system could observe the application as a user would experience it, which improved discovery quality and made the downstream reasoning more trustworthy.

Image processing and rendering layers mattered for similar reasons. In a security workflow that relied on browser automation and visual state observation, the system needed to interpret screens, document states, and capture evidence in a way that could be compared over time. Those capabilities allowed the platform to track visual changes, assess rendered content, and connect UI-level observations with backend data and validation logic. In other words, the system could reason over not just responses, but the state of the application in context.

This approach also helped the research focus on scale as a systems problem rather than a simple throughput problem. A platform that can orchestrate many independent scan tasks, distribute browser sessions, validate evidence, and queue follow-up analysis is more resilient than one that tries to do everything in a single runner. The design therefore separated discovery, validation, and reporting into distinct operational units, allowing work to be parallelized while preserving a coherent audit trail. That kind of decomposition mattered because security workflows were naturally bursty: some tasks needed immediate browser interaction, others needed slower validation, and others still required broader analysis across a large asset set.

The scalable design was therefore based on modular execution, shared state, and composable tooling. The system could grow by adding workers, plugin capabilities, and specialized execution contexts instead of by hard-coding every new workflow into a single engine. This made it more adaptable to larger environments and more realistic for organizations that needed to pair automated analysis with analyst-driven review.

## How the AI helped model bot detection and WAF behavior

A second, more subtle part of the research involved how AI could be used to understand the logic behind bot detection and web application filtering systems. In the conceptual design, the model was not being used to “break” protections in a reckless way. Instead, it was used to study patterns in how traffic, browser behavior, and challenge flows were being interpreted by defensive systems.

This perspective was important because modern bot defenses and WAFs did not operate on a single signal. They combined browser fingerprinting, request telemetry, challenge timing, anomalous behavior, and traffic consistency checks. A strong AI layer could help analyze those signals in aggregate, identifying which patterns looked natural versus which ones were likely to trigger suspicion. In that sense, the AI functioned as a reasoning layer for understanding detection logic rather than a mechanism for bypassing it by force.

The value of the approach was that it made the system more adaptive. When a target environment responded with challenge pages, rate limiting, or stricter validation, the platform could use context from prior interactions to reason about likely causes and decide whether a different execution path, auth flow, or validation model was appropriate. Rather than blindly replaying the same request sequence, the system could interpret the challenge as a signal about the target’s defensive posture and adjust its workflow accordingly.

That was where the balance mattered. The system used AI to improve compatibility with operational reality, not to generate unsafe or indiscriminate exploitation behavior. The goal was to understand how a target was protecting itself, how automated activity was being classified, and how to keep testing legitimate under the right conditions. In a research context, that kind of analysis could help security teams reason more clearly about the difference between benign automation and behavior that looked malicious to a defensive layer.

## Cost analysis: why the architecture mattered more than frontier-model pricing

The real impact of AI on this kind of system was not simply that it added intelligence. It was that it changed the economic logic of how intelligence was produced and applied. A frontier model could be powerful, but that power often came with high cost, uneven latency, and a weak relationship to the rest of the workflow. Not to mention the random 'guardrails' that only the cool kids who pay get to get around. In contrast, this architecture treated the model as a component inside a larger system rather than as the center of gravity of the entire operation.

That distinction mattered. A frontier model, used indiscriminately, could become the most expensive part of the stack while also producing outputs that were not fully grounded in the target state, the auth context, or the prior evidence. The harness avoided that problem by ensuring the model only saw the information it needed, only for the tasks where reasoning mattered, and only within a workflow that validated results before they were accepted.

This design created a clear advantage over relying on frontier models alone. Instead of sending broad, expensive, and often underconstrained prompts into a high-cost system, the platform could localize the decision points, structure the context, and then decide whether a smaller or more specialized model was sufficient. The result was a workflow that could be more cost-efficient without giving up relevance, traceability, or operational control.

In practical terms, the system could often do more with a lower-cost or locally hosted model because the harness did the heavy lifting: it assembled structured context, preserved state, bounded the task, and enforced validation. That meant fewer expensive API calls, less wasted inference, and more reliable output. It also meant the system was not hostage to the pricing, rate limits, or availability of a single frontier provider.

The cost advantage was therefore architectural, not merely operational. The project was not trying to outspend a frontier model; it was trying to stack the right context, the right task boundaries, and the right validation layer so that the system could get more value from cheaper AI components. That was the more compelling argument for this kind of research: not that AI was cheap in the abstract, but that it became much more economically viable when it was embedded in a disciplined system instead of being treated as a standalone premium feature.

All this said via burp if you could use frontier models by the time this posts then you could also if you rich and part of the cool kids i guess.....

## Conclusion

This might have presented as a finished scanner with an AI wrapper. But it was better understood as the start of a research concept for a security platform designed around the way testing actually worked in the real world: messy, iterative, evidence-driven, and operationally complex.

The architecture, user flows, and validation model all pointed to a broader idea: the goal was not to generate more alerts, but to produce better signal. A platform that could discover intelligently, reason carefully, validate rigorously, and present findings clearly would be far more useful than a tool that simply produced noise at scale.

And when an application was fully deployed with 2FA enabled, the proposed system still had a path to automated validation—because the real work was not only finding the target, but reaching it under the same trust and authentication conditions that actual users experienced.

The broader conclusion was that such a system could help teams move from raw command data model for web app tentesting data to trusted decisions—without losing the rigor that security work demanded. This could feed into a red teaming system to aid another system in full scope red teaming to aid its decision making as a sub agent or swarm leader for a swarm as part of a larger swarm. 

But like i say here this could all be just a theory....maybe idk :)

As a closing thought i will say the only thing i think this could be missing as an improvement is a custom trained model.<---

But i will say...this system may have all the data needed to do so.

It would be designed to self improve after every try at the target by learning from failures and successes.

[back](./)
