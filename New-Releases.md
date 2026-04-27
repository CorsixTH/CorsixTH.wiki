# New versions
CorsixTH aims for an **annual release cycle** as part of best efforts. That is to say, roughly every **12 months**.
There are often factors of slippage, such as critical bugs, or lack of volunteer time, that may extend this window. 
There is additionally no harm if a release can be ready before the 12 month window due to significant advances in the game's maturity.

# Preparing for release
A period of cyclic testing is involved the start of a new release to be planned.
This _usually_ consists of 2 betas and 1 release candidate on average.

The below table gives a rough timeline of events for release.
| Time before Release | Description  of events | Name of preview release (if any) |
|---------------------|------------------------|----------------------------------|
| 6 weeks (42 days) | Changelog to be drafted. | N/A |
| 5 weeks (35 days) | New/amended String freeze. No new strings to be added. Any affected PRs should be held back.  | N/A |
| 4 weeks (28 days) | Feature freeze. No new features are to be added, any current approved bug tickets to be merged.<br> Finalise changelog. | Beta 1 |
| 3 weeks (21 days) | Fix any critical bugs identified in Beta 1. | Beta 2 (if required) |
| 2 weeks (14 days) | Fix any critical bugs identified in Beta 2 (if created). | Release Candidate 1 |
| 1 week (7 days) | Buffer for additional Release Candidate(s).<br> Otherwise prepare final release & complete final changelog.* | Release Candidate 2 and beyond (if required) |
| Release (0 days) | Release final version. Update required channels (socials, website). | N/A |

<sup>* - There must always be at least a 1 week buffer from when the release is finalised and when it is made live.</sup>

# Notifying packagers
CorsixTH does not first-party build releases for MacOS and AppImage (Linux). 
However, as we host these artifacts on our official channels the maintainers must be notified in due time of any preview and final release.
The same goes for our other third-party packagers such as Flatpak and Linux repositories.
There is a mechanism in GitHub to notify users, as well as a packaging channel on Discord.

# Notifying Beta testers
CorsixTH has an open Beta Tester programme for those who indicate an interest in being notified about preview releases.
They can be tagged from Discord and have their own discussion channel.
As they are still volunteers, their dedication to testing depends on their individual availability.

# Process as a flowchart (includes hotfix scenarios)
<img width="716" height="923" alt="corsixth-release-flow-final" src="https://github.com/user-attachments/assets/b6d9f892-d8a7-41ea-9065-6ee8094b5a3c" />


<!-- Want to edit this flow? Download the zip containing the raw XML file here and open at https://app.diagrams.net/ 

[corsixthrelease.zip](https://github.com/user-attachments/files/27136961/corsixthrelease.zip)

-->