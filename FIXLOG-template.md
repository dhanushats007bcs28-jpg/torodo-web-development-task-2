Task 2: Bug-Fix Sprint with a Fix Log.

# Fix log

One row per ticket, in ticket order.

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-101 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-102 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-103 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-104 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-105 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-106 | Fixed | A general CSS rule overrode the individual status badge colours. | `css/style.css` – Added separate styles for Running, Delayed and Cancelled badges. | Checked the colours of all status badges. | [Commit](https://github.com/dhanushats007bcs28-jpg/torodo-web-development-task-2/commit/aa0117d) |
| WEB-107 | Fixed | A fixed image height distorted the jetty photograph. | `css/style.css`, `jetties.html`, `img/island-jetty.png` – Preserved image proportions and replaced the illustration. | Checked the jetty photograph on the Jetties page. | [Commit](https://github.com/dhanushats007bcs28-jpg/torodo-web-development-task-2/commit/2872681) |
| WEB-108 | Fixed | The Lohapul link target did not match the section ID. | `jetties.html` – Corrected the section ID to `lohapul`. | Clicked the Lohapul link and checked navigation. | [Commit](https://github.com/dhanushats007bcs28-jpg/torodo-web-development-task-2/commit/f434215) |
| WEB-109 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-110 | Fixed | The time display needed consistent two-digit formatting. | `js/next-ferry.js` – Added zero-padding for hours and minutes. | Checked the displayed ferry time format. | [Commit](https://github.com/dhanushats007bcs28-jpg/torodo-web-development-task-2/commit/2f3933d) |
| WEB-111 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-112 | Fixed | The Fares page had an incorrect title and lacked a meta description. | `fares.html` – Added the correct page title and meta description. | Checked the Fares page browser tab title. | [Commit](https://github.com/dhanushats007bcs28-jpg/torodo-web-development-task-2/commit/818aa14) |
| WEB-113 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-114 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-115 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |
| WEB-116 | Won't fix | Outside the five required tickets selected for this sprint. | Not changed. | Not tested in this sprint. | |

## Notes

- Bugs found outside the required tickets: None recorded.
- One thing learned about browser developer tools: CSS selector specificity determines which styles are applied when multiple rules target the same element.
