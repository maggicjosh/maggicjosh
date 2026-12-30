[← Back to my profile](./README.md)

# Project Snow

**Windows 11 · Local AI · Manual testing**

I'm building a desktop assistant that runs a language model on my PC. I wanted to check two things separately. Would the model start reliably after a change to the software? Would the assistant respect my decision before opening an application?

## Switching to llama.cpp

I switched the assistant to `llama.cpp` for local inference, configured automatic model startup, and tested rolling back to an earlier version.

**All 10 migration checks passed** on the version I tested. I kept that result separate from the permission and saved-note tests below. Changing the model or startup settings would call for a fresh run.

## Testing a desktop permission

I chose Notepad because I could see the result directly. I checked what happened when I approved the action and when I declined it.

| My response | Expected behavior | What I observed |
| --- | --- | --- |
| Approve | Open Notepad | Notepad opened |
| Decline | Leave Notepad closed | Notepad stayed closed |

Testing both paths matters. A successful launch shows that the action works. A successful refusal shows that my decision affected the outcome.

## Following up on saved notes

I tested **7 scenarios** involving access to saved notes and flagged **4 for follow-up**. I haven't counted those four as resolved.

For the next round, I'll use sample notes and record the following for each case.

- What the user asked for and which note should be available
- What the assistant actually returned
- Whether I can reproduce the result after restarting the assistant
- What changed after the fix

## Next permission test

One test I want to run is to approve a launch, close Notepad, then decline a second launch. The second request should require a fresh decision. I'll record whether a new window opens and whether the behavior changes after a restart.
