from collections.abc import Callable
from dataclasses import dataclass
from typing import Any, Protocol
class RowIndexPath(Protocol):
    section: int
    row: int
class FocusEvent(Protocol):
    target: Any

class KeyboardEvent(Protocol):
    key: str
@dataclass(frozen=True)
class SectionListProps:
    # Called when a row obtains focus, no matter how
    on_row_focus: Callable[[RowIndexPath, FocusEvent], None] | None = None
