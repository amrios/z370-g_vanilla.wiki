This table represents the macOS release and OpenCore version that each configuration file was tested on. You can access the configuration file used by using the branch menu on GitHub. This table suggests functionality, but doesn't guarantee it.



### Key

**SP** - Supplemental Update.

*blank* - Functionality unknown, use with caution.

**OK** - Release successfully applied with no broken features other than the ones listed in the README.

**GOLD** - Release works, but has some slight visual problems that can be ignored.

**BRONZE** - Release boots and functions, but has moderate issues that hinders regular use.

**BAD** - Release experiences major issues that hinders regular use.

**TEST** - Not enough information to determine.

## 12.X - Monterey

UPGRADE: Update applied just like a real Mac, used internal upgrader. No changes needed.
Sorry for lack of updates, I'm busy right now. I have skipped straight to 0.7.4 rather than doing every update incrementally.

|             | **12.0.1** |
|-------------|------------|
| **OC0.7.4** | TEST       |

NOTE: (OC0.7.4, 12.0.1) - GPU issue is at least fixed.

## 11.X - Big Sur

UPGRADE: Update applied just like a real Mac, used internal upgrader. No changes needed.

|             | **11.0.1** | **11.1.0** | **11.2.0** | **11.6.0** |
|-------------|------------|------------|------------|------------|
| **OC0.6.7** | OK         | OK         | OK         | BRONZE     |
| **OC0.6.6** | OK         | OK         | OK         |            |
| **OC0.6.5** | OK         | OK         | OK         |            |
| **OC0.6.4** | OK         |            |            |            |
| **OC0.6.3** | OK         |            |            |            |

NOTES: (OC0.6.7, 11.6.0) Certain types of GPU usage will cause a kernel panic or black screen. Avoid 3D applications. Update to OC0.7.4

## 10.15 - Catalina

NOTES: OC0.5.8 is featured in more columns since my recovery USB used OC0.5.8 for quite a while.

|             | **10.15.4** | **10.15.4 SP1** | **10.15.5** | **10.15.5 SP1** | **10.15.6** | **10.15.6 SP1** | **10.15.7** | **10.15.7 SP1** |
|-------------|-------------|-----------------|-------------|-----------------|-------------|-----------------|-------------|-----------------|
| **OC0.6.3** |             |                 |             |                 |             |                 |             | OK              |
| **OC0.6.2** |             |                 |             |                 |             | OK              | OK          | OK              |
| **OC0.6.1** |             |                 |             |                 |             | OK              | OK          |                 |
| **OC0.6.0** |             |                 | OK          | OK              | OK          | OK              | OK          |                 |
| **OC0.5.9** |             |                 | OK          |                 |             |                 |             |                 |
| **OC0.5.8** | OK          | OK              | OK          | OK              |             |                 |             |                 |

