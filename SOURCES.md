# Sources and Rationale

Research and documentation are used as design guidance, not as a claim that one teaching sequence or note format is universally optimal.

## Agent Skill format and runtime discovery

1. OpenCode, **Agent Skills** — https://opencode.ai/docs/skills
   - Documents the SKILL.md folder format, required name and description frontmatter, progressive loading, and global discovery including ~/.agents/skills/.
2. OpenAI, **Build skills** — https://learn.chatgpt.com/docs/build-skills?product=breeze
   - Skill folder with SKILL.md, required metadata, and optional supporting files.
   - Progressive disclosure: metadata is discoverable first; supporting content can be loaded as needed.
3. OpenAI Codex, **Agent Skills** — https://developers.openai.ac.cn/codex/skills
   - Documents Codex personal skill location and manual skill creation.

## Obsidian note compatibility

1. Obsidian Help, **Obsidian Flavored Markdown** — https://help.obsidian.md/Editing+and+formatting/Obsidian+Flavored+Markdown
   - Documents Obsidian-specific extensions including wikilinks, embeds, block references, and callouts, alongside CommonMark, GitHub Flavored Markdown, and LaTeX.
2. Obsidian Help, **Properties** — https://help.obsidian.md/Editing+and+formatting/Properties
   - Documents YAML frontmatter properties and supported value types.
3. Obsidian Help, **Basic formatting syntax** — https://obsidian.md/help/syntax
   - Documents internal links and standard Markdown formatting.

## Learning science

1. Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J., & Willingham, D. T. (2013). *Improving Students' Learning With Effective Learning Techniques: Promising Directions From Cognitive and Educational Psychology*. Psychological Science in the Public Interest, 14(1), 4–58.
   - DOI: https://doi.org/10.1177/1529100612453266
   - Practice testing and distributed practice received high-utility assessments in the review; self-explanation and interleaving received more qualified assessments.
2. Roediger, H. L., & Karpicke, J. D. (2006). *Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention*. Psychological Science, 17(3), 249–255.
   - DOI: https://doi.org/10.1111/j.1467-9280.2006.01693.x
   - Retrieval tests improved delayed retention relative to repeated study in the reported experiments.
3. Chi, M. T. H., de Leeuw, N., Chiu, M.-H., & LaVancher, C. (1994). *Eliciting Self-Explanations Improves Understanding*. Cognitive Science, 18(3), 439–477.
   - DOI: https://doi.org/10.1207/s15516709cog1803_3
   - Supports eliciting explanations of connections and reasoning, while noting the original study's context and sample.
4. Bugg, J. M., & McDaniel, M. A. (2012). *Selective Benefits of Question Self-Generation and Answering for Remembering Expository Text*. Journal of Educational Psychology, 104(4), 922–931.
   - DOI: https://doi.org/10.1037/a0028661
   - In the reported study, generating and answering conceptual questions benefited memory for conceptual information relative to rereading; the benefit did not generalize to all question types. This supports treating learner questions as potentially useful conceptual signals, not assuming every question or note format has a universal memory benefit.
5. Atkinson, R. K., Derry, S. J., Renkl, A., & Wortham, D. (2000). *Learning from Examples: Instructional Principles from the Worked Examples Research*. Review of Educational Research, 70(2), 181–214.
   - DOI: https://doi.org/10.3102/00346543070002181
   - Reviews design principles for worked examples, including conceptual structure, self-explanation, and proximity to matched practice.
6. Camp, G. et al. (2026). *A Meta-Analysis of the Effectiveness and Boundary Conditions of Retrieval Practice, Distributed Practice, and Interleaved Practice in Authentic School Classrooms*.
   - DOI: https://doi.org/10.1007/s10648-026-10225-5
   - Reports average effects in authentic school classrooms while emphasizing moderators and boundary conditions. This supports adaptive rather than one-size-fits-all use.

## Practical interpretation

- Ask learners to retrieve, explain, and apply rather than only reread.
- Preserve learner questions because they reveal what the learner is actively trying to reconcile; answer and integrate them into the concept structure rather than merely archiving them.
- Use question-generation findings cautiously: the type of question and the learning material matter.
- Use worked examples when a learner lacks the prerequisites for productive independent problem solving.
- Fade support as the learner demonstrates competence.
- Space review when long-term retention matters, but choose timing and format based on the learning goal.
- Do not treat a research finding as a universal rule for every subject, learner, or lesson.

## v0.3 integrations
- Obsidian Canvas: https://obsidian.md/help/plugins/canvas
- JSON Canvas specification: https://jsoncanvas.org/spec/1.0/
- Official agent skills: https://github.com/obsidianmd/obsidian-skills
- Excalidraw: https://community.obsidian.md/plugins/obsidian-excalidraw-plugin
- Smart Composer: https://community.obsidian.md/plugins/smart-composer
- Copilot configuration: https://docs.obsidiancopilot.com/settings/
