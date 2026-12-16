[Home](../README.md) / [Bugs](./README.md) / **Untitled Bug**

# Untitled Bug

<table>
<tr>
<td valign="top">

### Overview
Write a short summary of this bug here. Explain how it appears in waves, its strengths, and its weaknesses.

### Strategy
* **Weakness:** Can be crushed easily due to low health.
* **Watch out for:** Moves fast (`4 tiles/sec`) and goes straight for your workers.

</td>
<td width="280" valign="top">

| Untitled Bug | |
| :--- | :--- |
|<img width="200" alt="Untitled Bug" src="../images/untitled-bug.png" />
| **Health** | `1` |
| **Damage** | `1` |
| **Speed** | `4 tiles/sec` |
| **Attack Rate** | `0.2 sec` |
| **Defence** | `0%` |
| **Damage Boost** | `0%` |
| **Can Shoot?** | ❌ False |
| **Can Be Crushed?** | ✅ True |
| **Can Daze Bugs?** | ❌ False |

</td>
</tr>
</table>

---

## AI & Targeting Behavior

<details>
<summary><b>Targeting Rules</b> (Click to expand)</summary>

| Target Type | Will Target? | Prioritizes? |
| :--- | :---: | :---: |
| **Defensive Buildings** | ❌ | ❌ |
| **Defensive People** | ✅ | ✅ *(unconfirmed)* |
| **Working People** | ✅ | ✅ *(unconfirmed)* |

</details>

<details>
<summary><b>Pathing & Building Priorities</b> (Click to expand)</summary>

| Priority Rule | Active? |
| :--- | :---: |
| **Closest Base Buildings** | ✅ |
| **Farthest Base Buildings** | ❌ |
| **Command Post** | ✅ |
| **Watch Tower** | ✅ |
| **Field Fort** | ✅ |
| **Shortest Path** | ✅ |
| **Farthest Path** | ❌ |
| **In Path** | ❌ |

</details>
