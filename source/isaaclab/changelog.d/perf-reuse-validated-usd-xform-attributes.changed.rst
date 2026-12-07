* Reused validated USD transform attribute handles in batched world-pose writes to avoid
  repeated attribute lookups. Views that opt out of validation still resolve late-authored transforms.
