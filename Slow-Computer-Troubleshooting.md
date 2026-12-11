# Slow Computer Troubleshooting Process

## Introduction

A slow computer is usually caused by:

- Overloaded system resources (CPU, RAM or Storage).
- Too many background or startup programs.
- Low free disk space.
- Thermal throttling.
- A user trying to run modern software on outdated hardware (hardware/software compatibility issue).
- A problematic Windows update.
- Malware infection.
- Corrupted system files.
- User profile problems.
- Outdated device drivers.
- Failing storage devices.

And many more.

**But it is good practice not to assume anything before identifying the root cause.**

The purpose of troubleshooting is to identify the actual cause of the problem and apply the appropriate solution without creating additional issues.

---

## Troubleshoot Time!

In this lab, I am using the CompTIA-style troubleshooting methodology to investigate and resolve a slow computer issue.
Disclaimer: All screenshots are from my own PC. This is just a simulated exercise and is not based on a real-world scenario.

### Lab Environment

| Item | Description |
|---|---|
| Operating System | Windows 11 |
| Troubleshooting Device | Windows 11 PC |
| Issue | Slow computer performance |
| Tools | Task Manager, Resource Monitor, Event Viewer, PowerShell, Windows Settings |
| Methodology | CompTIA Troubleshooting Methodology |

---

## Scenario / Ticket

A user submits a support ticket:

> "My computer has become very slow. It takes a long time to start up, applications take forever to open and sometimes the computer freezes."

As an IT Support technician, my responsibility is to investigate the issue, identify the root cause, implement a solution and verify that the computer is working normally again.

---

## Troubleshooting Methodology

### Step 1: Identify the Problem

The user reports that the computer is:

- Taking a long time to start up.
- Applications are slow to open.
- The computer freezes randomly.

Based on this ticket, I have a rough idea of what might be happening with the device.

However, the information is not sufficient to identify the root cause. I need to gather more information before proceeding.

### Step 2: Gather Information

In this step, I need to ask the user a few questions to narrow down the problem. This prevents me from wasting time attempting random solutions.

**Questions to ask the user:**

| Question | Purpose |
|---|---|
| When did the problem start? | Identify whether the issue began after an update, software installation or other changes. |
| Who is affected? | Determine whether the issue affects one user, one device, a department or multiple users. |
| Is the computer always slow? | Determine whether the problem is consistent or intermittent. |
| Does it happen with specific applications? | Identify application-related performance issues. |
| Have you installed new software recently? | Identify possible software conflicts. |
| Have you noticed unusual error messages? | Identify potential system or application errors. |
| Is the computer slow when browsing the internet only? | Separate network-related problems from computer performance problems. |
| Does the computer become slow after running for some time? | Investigate possible overheating or resource exhaustion. |
| Have you noticed unusual noises or frequent crashes? | Identify possible hardware or storage problems. |

**Important:** Determine whether the issue affects the entire computer or only one application.

After gathering information, I should also:

- Check whether the user has saved their important work.
- Confirm whether the user has recently made any system changes.
- Record the symptoms and relevant details in the ticket.

### Step 3: Establish a Theory of Probable Cause

Based on the information gathered, I can establish possible causes.

However, these are only theories, not confirmed causes.

Here are some examples of suspected causes and their symptoms:

| Suspected Cause | Possible Symptoms |
|---|---|
| High CPU usage | Applications respond slowly, system becomes unresponsive. |
| High RAM usage | Applications freeze, system becomes sluggish, excessive memory usage. |
| High Disk usage | Slow application loading, delayed file access, system freezing. |
| Too many startup programs | Windows takes a long time to boot. |
| Low disk space | Windows performance issues, insufficient space for temporary files and updates. |
| Malware infection | Unusual background processes, unexpected pop-ups or abnormal resource consumption. |
| Overheating | Performance decreases after prolonged usage, possible unexpected shutdowns. |
| Outdated drivers | System instability, device-related errors or performance problems. |
| Corrupted system files | Windows errors, application crashes or system instability. |
| Problematic Windows update | Performance issues started after a recent update. |
| Failing storage device | Frequent freezing, slow file access, disk errors or unusual drive behaviour. |
| User profile corruption | Problems occur with one particular Windows user account. |
| Software compatibility | A particular application performs poorly or crashes. |

**My initial investigation priorities:**

1. Check CPU, RAM and Disk utilization.
2. Check startup applications.
3. Check available storage space.
4. Investigate background processes.
5. Check Windows system health and recent errors.

I will investigate the most likely causes first rather than immediately making system changes.

### Step 4: Test the Theory to Determine the Cause

Now I need to test my theories using Windows diagnostic tools.

#### 4.1 Check System Resource Utilization

**Tool: Task Manager**

Steps:

1. Press `Ctrl + Shift + Esc`.
2. Open the Processes tab.
3. Observe CPU, Memory, Disk and Network utilization.
4. Identify processes consuming unusually high resources.
5. Open the Performance tab for additional information.

Things to investigate:

| Resource | What to Check |
|---|---|
| CPU | Is CPU utilization consistently high? Which process is consuming it? |
| Memory | Is RAM usage close to its available capacity? |
| Disk | Is disk utilization consistently at or near 100%? |
| Network | Is an application consuming excessive network bandwidth? |

**Important:** High utilization does not automatically mean something is wrong. Some applications legitimately require significant resources. Investigate which process is responsible and whether the usage is expected.


<img width="800" height="499" alt="1 Task-manager-processes-window-top-five-overuse-resources" src="https://github.com/user-attachments/assets/7ba28d03-6aa1-4134-b444-0bdfc50cb94d" />


<img width="800" height="500" alt="2 Check-total-RAM-consumption" src="https://github.com/user-attachments/assets/43419614-d3b3-46af-9b67-fafeda583233" />





#### 4.2 Check Background and Startup Applications

**Tool: Task Manager**

Steps:

1. Open Task Manager.
2. Navigate to Startup apps.
3. Review applications configured to start automatically.
4. Identify unnecessary applications with high startup impact.
5. Disable only applications that are not required during startup.

**Expected result:**

Reducing unnecessary startup applications can improve Windows boot time and reduce background resource consumption.

Do not disable security software, essential system components or business-critical applications without authorization.



<img width="805" height="500" alt="3 Start-up-app" src="https://github.com/user-attachments/assets/d4b1f993-b74c-4eef-a3c4-78e7d8517fc7" />





#### 4.3 Check Available Disk Space

**Tool: Windows File Explorer**

Steps:

1. Open File Explorer.
2. Select This PC.
3. Locate the Windows system drive (usually C:).
4. Check the available free space.

Alternative PowerShell command:

```powershell
Get-Volume
```

This displays information about available storage volumes.

**Expected result:**

The system drive should have sufficient free space for Windows operations, temporary files and updates.

If the drive is almost full, investigate unnecessary files and temporary data before performing cleanup.


This is a File Explorer
---
<img width="695" height="437" alt="12 File-explorer" src="https://github.com/user-attachments/assets/a0be1dd4-17fd-49c2-bcc8-bef6317e80b6" />



This is a Get-Volume command
---
<img width="491" height="265" alt="13 Get-Volume" src="https://github.com/user-attachments/assets/60d06b60-988e-4b2b-a213-63bd115d6350" />



#### 4.4 Check Resource Usage in More Detail

**Tool: Resource Monitor**

Steps:

1. Press `Win + R`.
2. Type:

```text
resmon
```

3. Press Enter.
4. Review the CPU, Memory, Disk and Network tabs.
5. Identify processes responsible for excessive resource consumption.

Resource Monitor provides more detailed information than Task Manager and can help narrow down which processes are affecting system performance.


<img width="959" height="478" alt="6 Resource-monitor" src="https://github.com/user-attachments/assets/1b00a31c-d29c-447c-9074-0673bcee4427" />




#### 4.5 Check Windows Event Logs

**Tool: Event Viewer**

Steps:

1. Press `Win + R`.
2. Type:

```text
eventvwr.msc
```

3. Press Enter.
4. Expand Windows Logs.
5. Select System.
6. Review recent Warning and Error events around the time the problem occurred.
7. Check Application logs if the issue involves a particular application.

**What to investigate:**

- Disk-related errors.
- Unexpected system shutdowns.
- Driver-related errors.
- Application crashes.
- Windows Update errors.

Do not assume every warning or error is related to the performance issue. Correlate the event timestamps with the user's reported symptoms.


<img width="959" height="505" alt="7 Event-viewer" src="https://github.com/user-attachments/assets/1156dade-579e-4571-84ed-1f14179c4938" />



#### 4.6 Check System File Integrity

If there are indications of Windows system file corruption, use System File Checker.

Open Command Prompt as Administrator.

Run:

```cmd
sfc /scannow
```

This scans protected Windows system files and attempts to repair corrupted files.

.

<img width="548" height="256" alt="10 scan-system-file-integrity-3-no-violation" src="https://github.com/user-attachments/assets/ed27aaab-159a-407f-b695-85697dbfe752" />



If SFC reports that it cannot repair some files, run DISM:

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

After DISM completes, run SFC again.

**Note:** These commands should be used when system file corruption is suspected, not as an automatic first step for every slow computer issue.



#### 4.7 Check for Malware

**Tool: Windows Security**

Steps:

1. Open Windows Settings.
2. Navigate to Privacy & security.
3. Select Windows Security.
4. Open Virus & threat protection.
5. Update security intelligence if necessary.
6. Run a Quick scan.
7. Perform a Full scan if further investigation is required.

If malware is detected, follow the organization's security incident response procedure.

Do not simply delete suspicious files manually.



<img width="604" height="476" alt="14 Security" src="https://github.com/user-attachments/assets/9d9ffca8-65d1-47fa-b289-b86bbeaabc79" />




---

### Step 5: Establish a Plan of Action and Implement the Solution

After completing the investigation, I should have enough information to identify the most likely root cause.

Before implementing any solution:

- Explain the findings to the user.
- Obtain authorization where required.
- Back up important data if the proposed action could affect it.
- Consider the impact of the change.
- Prepare a rollback plan for significant changes.

Possible corrective actions:

| Identified Problem | Recommended Solution |
|---|---|
| Excessive startup applications | Disable unnecessary startup applications. |
| High CPU usage | Investigate the responsible process and update, repair or remove the problematic application if appropriate. |
| High RAM usage | Close unnecessary applications, investigate memory leaks or consider a RAM upgrade. |
| High Disk usage | Investigate the responsible process, storage health and disk performance. |
| Low disk space | Remove unnecessary temporary files and perform approved disk cleanup. |
| Malware infection | Follow the organization's malware removal and incident response procedures. |
| Corrupted system files | Run DISM and SFC to repair Windows components. |
| Outdated drivers | Install appropriate drivers from the device manufacturer's official website. |
| Problematic Windows update | Investigate the update and follow approved update rollback or remediation procedures. |
| Overheating | Check cooling fans, ventilation and dust buildup; arrange hardware servicing if necessary. |
| User profile corruption | Test with another account and investigate profile repair or migration options. |
| Software compatibility | Update the application or verify its hardware and OS requirements. |

**Important:** Apply only the solution that addresses the identified cause. Avoid performing multiple unnecessary changes at once because this makes it difficult to determine which action resolved the problem.

---

### Step 6: Verify Full System Functionality

After implementing the solution, I need to verify that the computer is operating normally.

Verification checklist:

- [ ] Restart the computer.
- [ ] Check whether Windows startup time has improved.
- [ ] Open the applications previously reported as slow.
- [ ] Observe CPU, Memory and Disk utilization.
- [ ] Check whether the computer still freezes.
- [ ] Confirm that the user can access their files and applications.
- [ ] Confirm that network connectivity is working.
- [ ] Check for any new system errors.
- [ ] Ask the user to confirm whether the issue has been resolved.

**Important:** The troubleshooting process is not complete just because the computer appears faster. I must confirm that the original symptoms have been resolved and that no additional problems have been introduced.

If the issue persists, return to the investigation stage and reconsider the probable causes.

---

### Step 7: Document Findings and Close the Ticket

Once the issue has been resolved, document the troubleshooting process.

A good IT Support ticket should include:

- Original reported issue.
- Affected device and user.
- Symptoms observed.
- Diagnostic tools used.
- Findings and evidence.
- Identified root cause.
- Corrective actions performed.
- Verification results.
- Final ticket status.

#### Example Ticket Documentation

**Ticket Title:** Slow Computer Performance

| Item | Details |
|---|---|
| Issue | Computer takes a long time to start and applications are slow to open. |
| Operating System | Windows 11 |
| Symptoms | Slow startup and delayed application loading. |
| Diagnostic Tool | Task Manager |
| Finding | Several unnecessary applications were configured to launch during startup. |
| Root Cause | Excessive startup applications consuming system resources. |
| Solution | Disabled unnecessary startup applications through Task Manager. |
| Verification | Restarted the computer and tested application loading. |
| Status | Resolved |

**Resolution Summary:**

The computer performance issue was investigated using Task Manager. The investigation identified multiple unnecessary startup applications consuming system resources.

After obtaining the appropriate authorization, unnecessary startup applications were disabled.

The computer was restarted and application loading was tested again. The user confirmed that the performance had improved.

**Ticket Status: Resolved.**

---

## Troubleshooting Flow Summary

The following is the overall troubleshooting process:

```text
START
  |
  v
Identify the Problem
  |
  v
Gather Information
  |
  v
Establish a Theory of Probable Cause
  |
  v
Test the Theory
  |
  +---- Theory Confirmed? ---- No
  |                              |
  |                              v
  |                       Establish Another
  |                       Probable Cause
  |                              |
  |                              +---- Back to Testing
  |
 Yes
  |
  v
Establish a Plan of Action
  |
  v
Implement the Solution
  |
  v
Verify Full System Functionality
  |
  +---- Issue Resolved? ---- No
  |                            |
  |                            v
  |                     Reinvestigate
  |
 Yes
  |
  v
Document Findings
  |
  v
Close the Ticket
  |
  v
END
```

---

## Lessons Learned

Through this troubleshooting exercise, I learned that a slow computer can have multiple possible causes. It is important to investigate the symptoms systematically instead of immediately applying random fixes.

Some important takeaways:

1. **Never assume the root cause.** Always gather sufficient information before troubleshooting.
2. **Use diagnostic tools.** Task Manager, Resource Monitor and Event Viewer are useful tools for investigating Windows performance issues.
3. **Follow a structured methodology.** A systematic approach reduces unnecessary troubleshooting steps.
4. **Document everything.** Proper documentation makes it easier for other technicians to understand what happened and what actions were performed.
5. **Verify the solution.** Always confirm that the original problem has been resolved before closing the ticket.

---

## References

- Microsoft Learn – [Troubleshoot Windows performance issues](https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/)
- Microsoft Support – [Improve PC performance in Windows](https://support.microsoft.com/en-us/windows/tips-to-improve-pc-performance-in-windows)
- Microsoft Learn – [System File Checker (SFC)](https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e)
- CompTIA A+ – Troubleshooting Methodology

---

**End of Documentation**
