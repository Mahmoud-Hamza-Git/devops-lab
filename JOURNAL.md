# Journal

What broke in the lab, why, and how I fixed it. Newest first.

## 2026-12-19: Shell keeps waiting because of an indented `EOF`

- **Broke:** Copying the "Add Docker's apt repository" command from my README never finishes. The shell keeps waiting for more input.

  ```text
  sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
  Types: deb
  ...
     EOF
  ```

- **Why:** `<<EOF` tells the shell to read text until it finds a line that contains only `EOF`. My closing `EOF` had spaces before it, so the shell treated it as normal text.
- **Fix:** Removed the spaces before the closing `EOF`. I also replaced the numbered list in the README with headings, so code blocks are no longer indented.
- **AI mistake:** none
