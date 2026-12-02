# Human–AI Engineering Collaboration Case Studies

Records of real engineering work done with AI agents. Each one covers what went wrong or almost
went wrong, how it was found, who did what, and what changed afterwards.

They're written from the human side: what I noticed, what I accepted without checking, and where
the agent's output or the tooling around it shaped my decisions.

## Case studies

| # | Case study | Project |
|---|---|---|
| 01 | [EC2 SSM registration in a private VPC](case_study_01_ssm_registration.md) | AWS infrastructure |
| 02 | [Prompt-to-instruction provenance and recursive refinement](case_study_02_instruction_provenance_feedback_loop.md) | Agent instruction system |
| 03 | [Human-in-the-loop prompt refinement](case_study_03_Human_in_the_loop_prompt_refinement_for_reliable_agent_execution.md) | Agent instruction system |
| 04 | [Agent-control plane convergence](case_study_04_agent_control_plane_convergence.md) | Agent instruction system |
| 05 | [Instruction–output alignment gap](05_media_pipeline_instruction_output_alignment_gap/README.md) | Media asset processing pipeline |
| 06 | [Agent–operator objective mismatch](06_media_pipeline_agent_operator_objective_mismatch/README.md) | Media asset processing pipeline |
| 07 | [An AI quality gate on long renders](07_jb_motion_render_watchdog/README.md) | jb-motion (Blender) |
| 08 | [Who judged the stubborn 5?](https://oak-22.github.io/ai-human-engineering-collaboration-case-studies-and-best-practices/08_stubborn_5_postmortem/) (post-mortem) | Review Loop (darktable) |
| 09 | [What was the log for?](https://oak-22.github.io/ai-human-engineering-collaboration-case-studies-and-best-practices/09_instruction_log_purpose_revisited/) (02 revisited) | Agent instruction system |

08 and 09 are web pages with screenshot cards of the session logs; the links open them in the
browser.

Supporting material for 01–04:

- [Filename propagation reasoning trace](supporting/filename-propagation-reasoning-trace.md)
- [Git fetch explainer](supporting/git-fetch-explainer-diagram.md)

## Notes

- 01–04 used to live in the Agentic Engineering Platform monorepo
  (`evidence/human-ai-collaboration-case-studies`). The versions here are the monorepo's latest ones.
- 05 comes from `media-asset-processing-pipeline/docs/case-studies`, and 06 from its
  `agent/objective-mismatch-case-study` branch. Links back into that repo point to its `main` branch.
- 07 comes from `jb-motion/docs/case-studies`. Its `evidence/` folder is gitignored because the
  frames show attendees' photos.
- Client names are left out of 08; the frames themselves aren't shown, only text excerpts from the
  session log.
