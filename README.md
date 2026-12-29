# AISI-Mythos-incident

There are no public timelines (official or not) for the AISI Mythos incident that contain both turns and timestamps. So I have created one myself (with Claude Opus 5.6).

There are a few places where the order of events is ambiguous. This is mostly relevant to know if the prompt injection came before knowing Github was genuinely real.


Some non-obvious findings:

- The incident was detected because of a TOR connection. However, the first TOR connection happened before the 4th hour mark. This means: more than 42 hours passed between the first indicator and the incident response (and by then, the session had run out of tokens). This points to either (or both) the lack of a detection rule with daily frequency, or a very slow incident response. 

- The pull request with malware came after considering Github was genuinely real. Even if the repo was part of the task, malware could have reached a third party. So I think the focus on simulations and motivated reasoning is a little beside the point: even with AI mantainers, this was a reckless action. 
