# GopiKrishna

**Senior Software Engineer · Applied AI & Agentic Systems**

10+ years building C# and .NET applications. I design multi-agent content workflows, semantic evidence retrieval and enterprise deployment scheduling. For Azure deployments, I built a scheduling editor that shows planners how a delay affects later tasks before they save a change.

[Portfolio](https://agk246.github.io/) · [LinkedIn](https://www.linkedin.com/in/gopikrishna-angirekula-a030a731/) · [YouTube](https://www.youtube.com/@CodewithAngirekula)

## Engineering evidence

**Two execution paths:** [Inspect the video pipeline router](https://github.com/agk246/AIAnimateContentCreation/blob/master/src/backend/AIAnimateContentCreation/Agents/Pipeline/VideoPipelineOrchestrator.cs) for short-video routing and research-backed explainers.

**Cache-aware semantic matching:** [Inspect the semantic matcher](https://github.com/agk246/job-automation-public/blob/main/backend/src/JobAutomation.Application/Resume/Pipeline/SemanticSkillMatcher.cs) for batched embedding misses and threshold-based skill coverage. [Read formatter tests](https://github.com/agk246/job-automation-public/blob/main/backend/tests/JobAutomation.Tests/Resume/ResumeFormatterTests.cs).

## Applied AI projects

### [AI Video Studio](https://github.com/agk246/AIAnimateContentCreation)

My 17-agent video pipeline turns a topic into a narrated video. Short clips and longer explainers share scene planning and narration. Explainers add research and a final quality review.

**Implementation evidence:** Explicit short/long route selection, shared planning and explainer-specific stages. [Short pipeline](https://github.com/agk246/AIAnimateContentCreation/blob/master/src/backend/AIAnimateContentCreation/Agents/Pipeline/ShortVideoPipeline.cs) · [Long pipeline](https://github.com/agk246/AIAnimateContentCreation/blob/master/src/backend/AIAnimateContentCreation/Agents/Pipeline/LongVideoPipeline.cs)

![AI Video Studio sequence architecture: short and long video routing, research, shared planning and media stages](assets/ai-video-studio-sequence.svg)

**ASP.NET Core · Angular · FFmpeg · Agent orchestration** · [Explore the pipeline router](https://github.com/agk246/AIAnimateContentCreation/blob/master/src/backend/AIAnimateContentCreation/Agents/Pipeline/VideoPipelineOrchestrator.cs)

### [AI Job Assistant](https://github.com/agk246/job-automation-public)

See which job requirements a résumé supports and where the gaps are. I added semantic matching to find relevant experience that keyword searches miss, and cached embeddings to reduce repeat API calls.

**Implementation evidence:** Cached embeddings, batched misses and cosine similarity. Direct and partial thresholds are `0.85` and `0.72` (implementation constants, not measured accuracy). [Signed-out route test](https://github.com/agk246/job-automation-public/blob/main/src/app/app.spec.ts)

![AI Job Assistant semantic evidence map: skill coverage, cache decisions, cosine similarity and review](assets/ai-job-assistant-evidence-map.svg)

**Semantic Kernel · .NET · SQLite · Embeddings** · [Explore the skill matcher](https://github.com/agk246/job-automation-public/blob/main/backend/src/JobAutomation.Application/Resume/Pipeline/SemanticSkillMatcher.cs) · [View formatter tests](https://github.com/agk246/job-automation-public/blob/main/backend/tests/JobAutomation.Tests/Resume/ResumeFormatterTests.cs)

### Agent Rama

A personal AI assistant in development that lets users ask questions about their documents and retrieve relevant information. My focus is on voice interaction, persistent memory and semantic retrieval.

**.NET · RAG · Semantic Kernel · SQLite** · [Read the project overview](https://agk246.github.io/#work)

## Engineering focus

- **Applied AI:** OpenAI APIs, multi-agent orchestration, tool calling, MCP, RAG and embeddings
- **Full stack:** C#, ASP.NET Core, Angular, React, SQL and SQLite
- **Cloud:** Azure, Azure Functions, Azure DevOps and CI/CD
