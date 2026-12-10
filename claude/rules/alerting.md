---
paths:
  - "**/alerts/**/*.{yaml,yml}"
  - "**/*rules*.{yaml,yml}"
---

# Alert rules

Written in the Prometheus rule format, which Prometheus, vmalert, Thanos
and Mimir all read. Wrap it in the operator's resource where one is used.
A codebase's own conventions or checks win.

## Signal over noise
- Alert only when someone must act. Anything else is a dashboard.
- Alert on the symptom, not the cause, e.g. clock skew rather than NTP
  not syncing.
- One problem, one alert. Where one alert explains another, e.g. a host
  down and its targets down, add an inhibit rule to mute the rest.
- Start from a small baseline and add alerts as real problems turn up.

## Each rule
- Starts with a comment. Line one is the condition in plain English:
  "When <condition>, send a <severity>." The lines after say why: the
  threshold, the `for` duration and what was tried. Don't restate the
  expression.
- Alert names in UpperCamelCase. Reuse the upstream name, e.g. from
  kube-prometheus, when the alert means the same thing.
- A `severity` label of `critical`, `warning` or `info`.
- `summary` and `description` annotations, plus `runbook_url` where a
  runbook exists. The description says what's wrong with values from the
  alert, and where to look first.

## Done means
- A unit test, e.g. `promtool test rules` or `vmalert-tool unittest`.
- A backtest over the last 30 days of real data, to check it isn't noisy.
- A runbook, following the runbooks rule.
- Seen to fire and resolve end to end.
