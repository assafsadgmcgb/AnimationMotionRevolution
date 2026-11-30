# AMRR 0.3 compatibility build for Skyrim SE 1.5.97

[中文指南：安装、INI 参数和 HKX 注释](docs/AMRR-0.3-zh-CN.md) · [中文注释 INI](package/SKSE/Plugins/AnimationMotionRevolution.ini) · [发布下载](https://github.com/assafsadgmcgb/AnimationMotionRevolution/releases/tag/amrr-0.3-nat-compat)

This branch starts at [D7ry’s segmented motion-warping commit](https://github.com/D7ry/AnimationMotionRevolution/commit/0940adf4a44b4970752c71ee41f7f0c90805b93f). The start sample advances persistent translation state. The end sample uses a copy of that state so consecutive overlapping intervals do not trigger unnecessary resets. A backward start sample still follows the original reset logic. Segmented motion warping, edge protection, and the existing INI remain in use.

Install the optional ZIP as an override for AMRR 0.3 on Skyrim SE 1.5.97. Keep your existing `AnimationMotionRevolution.ini`. The companion [NPC Attack Tracking release](https://github.com/assafsadgmcgb/NPCAttackTracking/releases/tag/v0.9.2) corrects the NPC’s horizontal movement direction after tracking turns.
