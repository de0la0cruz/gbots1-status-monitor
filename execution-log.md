

### 2026-12-03T16:44:55-05:00 — run.exe play 
- app: gbots1-status-monitor | model: qwen2.5:7b-instruct | host: http://127.0.0.1:11434 | status: OK | secs: 17.4

> 1. Open `PLAY.html` in a browser.
> 2. **Gate:** Ensure the browser is fully loaded and the page is interactive.
> 3. **Read:** Follow the instructions on the `PLAY.html` page to enumerate hosts, list running, finished, and failed jobs per host, flag disk below floor, stale heartbeats, and failed jobs, and produce a status board.
> 4. **Execute:**
>    - **Step 01: Enumerate hosts**
>      - List every host with reachability, free disk, and load.
>    - **Step 02: Enumerate jobs**
>      - List running, finished, and failed jobs per host.
>    - **Step 03: Check thresholds**
>      - Flag disk below floor, stale heartbeats, and failed jobs.
>    - **Step 04: Render the board**
>      - Produce a status board: one card per host, one row per job.
>    - **Step 05: Hand off**
>      - Send flags to the executor lane; the monitor itself changes nothing.
> 5. **Verify by read-back:**
>    - **Step 01:** Verify the list of hosts with reachability, free disk, and load.
>    - **Step 02:** Verify the list of running, finished, and failed jobs per host.
>    - **Step 03:** Verify the flags for disk below floor, stale heartbeats, and failed jobs.
>    - **Step 04:** Verify the status board: one card per host, one row per job.
>    - **Step 05:** Verify that flags were sent to the executor lane.
> 6. **Log:** Document the steps executed and the verification process in the browser’s console or a separate log file.
> 7. **File forward:** Append the log to the `INSTRUCTIONS.md` file or any other relevant log file in the repository.
> 8. **Gate:**
>    - Write-forward: Every run appends; nothing is overwritten or deleted.
>    - Any external act (posting, sending, publishing) needs explicit owner approval.
>    - Run a secret scan before every commit.
