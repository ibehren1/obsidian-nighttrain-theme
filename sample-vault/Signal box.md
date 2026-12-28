The timetable service picks the next departure. Call `nextDeparture()` with the current time.

```js
// Find the next train that hasn't left yet
const HOLD_MINUTES = 5;

function nextDeparture(stops, now) {
  const open = stops.filter((s) => s.departs > now - HOLD_MINUTES);
  if (open.length === 0) return null;
  return open.sort((a, b) => a.departs - b.departs)[0];
}
```

```python
class Signal:
    """A two-aspect signal guarding one block."""

    def __init__(self, block: str, clear: bool = False):
        self.block = block
        self.clear = clear

    def aspect(self) -> str:
        return "green" if self.clear else "red"
```
