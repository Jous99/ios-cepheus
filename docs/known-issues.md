# Known issues (2026-12-26)

| Issue | What is known | State |
| --- | --- | --- |
| iOS is not smooth | The CPU still draws the screen | Open: `backboardd` has to use the GPU |
| Photos stays blank | Its main thread waits for `checkpointd` (measured). Hypothesis: `checkpointd` waits for `fairplayd`, which restarts in a loop | Open |
| `vmd` (visual voicemail) uses a whole core all the time | One stack sample shows it connecting to telephony, which this port does not have. Hypothesis: it retries without a pause | A CPU limit is written, not compiled or tested |
| Bluetooth services restart in a loop | There is no Bluetooth support in this port | Open |
| Some apps (such as Maps) and the wallpapers are missing | Maps is not in the installed system; there is only one page of icons | Open |
| The date is wrong after each boot | No real-time clock | Open |
| Touch does not answer right after boot | It starts late on purpose: 120 s by default | Use `cepheustsdelay=20` |
| Boot arguments ignored | Everything after character 607 of the line is cut without a warning | Keep the line short |
| "Big cores first" (`0132`, `0134`) | With 512 MB it felt much slower; the cause was not isolated | Use `cepheusbig=0 cepheustrace=0` |

## Closed

- **Kernel panic with 3 GB of memory:** a physical address was cut to 32 bits. Fixed by `0135`.
- **`Invalid ticket lock` panic at `lock_ticket.c:134`, after `cpu_bootstrap` (2026-10-25):** seen with the kernel of the previous repo, based on ios-sweet.
  The current base boots past that point.
