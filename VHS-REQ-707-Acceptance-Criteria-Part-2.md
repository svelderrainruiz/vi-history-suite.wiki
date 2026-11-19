# VHS-REQ-707 Acceptance Criteria (part 2 of 2)

<!-- page-kind: note -->

  `Initializing headless LabVIEW` init marker, and the `starting LabVIEW
  Execution System` execution-ready marker (both millisecond-precision) — and
  derives the init-to-ready duration. Emitted timestamps are local wall-clock
  strings (the log records local time) while the derived duration is computed
  from a shared component epoch so the delta is time-zone independent;
  out-of-range calendar/clock components are rejected (fail closed) rather than
  silently normalized; a marker a failed launch never wrote is an explicit null
  (never fabricated), and it fails closed on a non-string or empty document and
  on a document lacking the `#Date:` LabVIEW-log
  header. Pure and deterministic.
