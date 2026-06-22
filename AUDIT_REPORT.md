# Structured Audit Report: ghgrab-termux

## Project Overview
**ghgrab-termux** is an interactive, dependency-free GitHub repository browser and downloader tailored for Termux (Android). It allows users to navigate repository trees and selectively download files/folders using a TUI built with Python's standard `curses` library.

## Architecture Analysis
The project follows a clean, modular architecture:
- **`ghgrab.py`**: Entry point and orchestrator.
- **`src/api_client.py`**: Handles GitHub Contents API interactions.
- **`src/tui.py`**: `curses`-based terminal user interface.
- **`src/downloader.py`**: Recursive traversal and streaming download engine.
- **`src/utils.py` & `src/models.py`**: Shared utilities and data structures.

The design is stateless and relies entirely on the Python standard library, achieving the "zero-dependency" goal.

## Dependency Review
- **Standard Library Only**: No external packages (`pip`) are used.
- **Risk**: Extremely low. No third-party vulnerabilities.
- **Recommendation**: Maintain this constraint to ensure ease of installation on Termux.

## Security Findings
- **Path Traversal Protection**: **PASS**. `src/downloader.py` correctly validates that resolved paths are within the target directory.
- **URL Injection**: **PASS**. `src/utils.py` uses `urllib.parse.quote` for all dynamic URL components.
- **Sensitive Data**: **PASS**. GitHub tokens are handled via environment variables and never logged or hardcoded.

## Priority Issues

### Critical
1. **File Handling Bug (`src/api_client.py`)**: `get_contents` expects a JSON list (standard for directories). When a path refers to a file, the API returns a dictionary, causing a crash during recursive resolution in `downloader.py`.

### High
2. **Navigation Inconsistency (`src/tui.py`)**: `Enter` key is mapped to start download, but `README.md` and common UX patterns suggest it should open directories. Currently, directories can only be opened with Right Arrow or 'L'.
3. **Flawed Parent Navigation (`src/tui.py`)**: The `go_up` logic inconsistently handles the navigation history stack, leading to incorrect state when backing out of deep directory structures.

### Medium
4. **Fuzzy Search Discrepancy (`src/tui.py`)**: Documentation claims "fuzzy subsequence filtering", but the implementation is a simple substring match.
5. **Missing Timeouts (`src/api_client.py`)**: Network requests lack timeouts, which could cause the TUI to hang indefinitely on poor connections.

### Low
6. **Overwrite Behavior (`src/downloader.py`)**: Files are silently overwritten without warning or a "skip/overwrite" prompt.
7. **Status UI Timing**: The status overlay in the TUI uses a frame-based timer which is inconsistent across different terminal speeds.

## Code Quality Findings
- **Modularity**: Excellent. Concerns are well-separated.
- **Readability**: High. Code is well-commented and follows PEP 8.
- **Redundancy**: Minor duplication in URL building logic between `api_client` and `utils`.

## Performance Findings
- **Network I/O**: Sequential directory traversal can be slow for very deep trees.
- **Memory**: Streaming downloads are memory-efficient.

## Feature & Improvement Opportunities
- **Feature**: Add "Select All" / "Deselect All" in the TUI.
- **Feature**: Support for branch/tag switching (currently defaults to the main branch).
- **UX**: Improve the progress bar to show overall progress (e.g., "File 3 of 10").
- **DX**: Add unit tests for the API client using `unittest.mock`.

## Proposed Execution Plan
1. **Phase 2.1 (Critical/High)**: Fix `get_contents` file handling, fix `Enter` key behavior, and correct `go_up` navigation logic.
2. **Phase 2.2 (Medium)**: Implement true fuzzy subsequence matching and add request timeouts.
3. **Phase 2.3 (Refactoring & Polish)**: Standardize status message timing and add overwrite protection/warnings.
4. **Phase 2.4 (Validation)**: Implement a test suite for core logic.
