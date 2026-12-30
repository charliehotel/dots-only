[🇰🇷 한국어](README.md) | [🏴󠁧󠁢󠁥󠁮󠁧󠁿 English](README.en.md)

<p align="center">
  <img src="images/Icon.png" width="112" alt="Dots Only icon">
</p>

# Dots Only

**A lightweight Mac app for chatting with your existing ChatGPT Dot and bringing text from open apps into your questions without copy-pasting.**

Starting in 0.1.1, you can also **ask your Dot to delegate work to subagents**. Let your Dot answer as usual, let it choose a model when you ask it to delegate, or pick the model and reasoning effort yourself.

**[Download](https://github.com/charliehotel/dots-only/releases)** · macOS 14+

## 0.1.1 demo (43 seconds)

<p align="center">
  <img src="images/Dots-Only-Promo-EN.gif" width="480" alt="43-second Dots Only 0.1.1 demo showing how to attach Notes context and ask your Dot to delegate work">
</p>

## Why I built it

ChatGPT Classic is showing a notice that **support ends on January 30, 2027**. The former Codex app became the [new ChatGPT desktop app](https://help.openai.com/en/articles/20001276-moving-to-the-new-chatgpt-desktop-app), which brings together Chat, Work, and Codex. Classic users are being directed to the new app, too.

<img src="images/ChatGPT%20Classic.png" width="640" alt="Notice in ChatGPT Classic: support ends on January 30, 2027">

The feature I used most in Classic was [Work with Apps](https://help.openai.com/en/articles/10119604-work-with-apps-on-macos). Once I'd connected my terminal or text editor, the text I was looking at could go along with my question. I could ask “Why am I getting this error?” without copying the output first.

When I talked to my Dot in the new ChatGPT app, I missed being able to pick an app and attach its context directly. I had to take a screenshot, copy and paste the text, or ask Computer Use to look at the screen. I ran into that extra step often enough that I built Dots Only.

I still use the ChatGPT app when I'm developing with Codex. When I just want to show my Dot a note or some terminal output and ask a quick question, I open Dots Only.

## First launch

The current build is **ad hoc signed**, with no Apple Developer ID signature or notarization. macOS may block the first launch of a downloaded copy on another Mac. If you can't verify where the app came from or whether it was modified, don't open it.

If you've verified the source and integrity of the download, but macOS says it **can't verify the developer**:

1. Try opening `Dots Only.app` once in Finder.
2. Go to **System Settings → Privacy & Security** and select **Open Anyway** for Dots Only in the Security section.
3. Check the app's name in the confirmation prompt, then confirm that you want to open it.

This adds an exception for Dots Only. You don't need to remove quarantine attributes or disable Gatekeeper. If macOS says the app is damaged or will harm your Mac, don't override the warning. See [Apple's guide to opening apps safely](https://support.apple.com/en-us/102445).

## Which permissions do I need?

- **Chat with your web Dot:** Sign in to ChatGPT in Dots Only. The ChatGPT desktop app doesn't have to be running.
- **Attach context from open apps:** Grant Dots Only macOS Device Control & Data Access (or Accessibility) permission. The ChatGPT desktop app isn't needed.
- **Let your Dot work directly on this Mac:** Connect this Mac to your Dot, allow device access, and keep the signed-in ChatGPT desktop app open. This is separate from the permission Dots Only uses to capture app context. [Dot device access guide](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot#can-my-dot-use-my-own-computer)

## How to use it

The red button closes the window without quitting. Click the Dock icon to reopen it, or press **⌘Q** to quit. Choose **Dots Only → About Dots Only** for the installed version, build number, and permissions guide. Switch instantly between Korean and English in **Dots Only → Language**. The app remembers your choice and follows the system language by default, using English when it isn’t Korean.

1. **Connect your Dot.** Open `Dots Only.app` and sign in to ChatGPT. Pick a Dot from the left sidebar, then click **Connect [Dot name]**. To switch Dots later, click the agent face in the bottom-right corner.
2. **Grant Device Control & Data Access.** Choose **Dots Only → App Context Permissions…** and click **Open System Settings**. Drag the app icon from the guide into **Privacy & Security → Device Control & Data Access** (or **Accessibility**, depending on your macOS version). If dropping is unavailable, use **+** to add the app instead. Turn access on for Dots Only. The guide closes when you grant access.
3. **Add app context.** Open the document or terminal tab you want to use. If you only want to send a specific passage, select it first. Click **Add App Context** in the bottom-left corner of Dots Only and pick the app. Dots Only takes the selected text if there is any, or text from the current editor or recent terminal output otherwise.
4. **Review and send.** Click an attached app's name to preview its context, or click **×** to remove it. You can attach context from multiple apps. Write your question and press **Enter** or click Send. Short context goes below your question in a single code block, labeled by app. Long context goes with the same message as a TXT attachment. Picking an app does not send anything on its own.

**Work/Codex remaining quota (0.1.5).** If your account’s dashboard shows both the 5-hour and 7-day limits, you can see both remaining percentages below the conversation. Hover for reset details and the last check time, or click to refresh. Dots Only reads the usage page using your existing ChatGPT sign-in and checks once a minute while a connected Dot window is open. It shows `-/-` if it can’t read the values. **This is not your Dot’s own usage.**

**Search the current Dot conversation (0.1.4).** Press **⌘F** to find text in your messages and your Dot’s replies. **Previous** scrolls up and loads older messages when needed. A count like `3/10` means the third match out of ten in the messages loaded so far. The count updates as earlier messages load. Search doesn’t require app context permission.

**Keep context attached (0.1.3).** In **Add App Context**, check **Keep Attached** next to an app, then add it. Its chip stays after you send. Dots Only checks the actual attachment again when you send another message: it attaches updated documents only if they changed, or just the new output from Terminal and iTerm2. Click **×** on the chip to stop sharing.

If Dots Only can't safely restore the selection in Obsidian, it won't force a whole-note selection. Select the text yourself and check the preview before sending.

Obsidian and Zed capture selected text first, or copy the whole active editor when nothing is selected.

**New message notifications (0.1.7).** While Dots Only is running, new messages from your Dot appear in macOS Notification Center with a message preview when you are using another app. The Dock badge shows the number of unread messages and clears when you return to the chat. Allow notifications on first launch, or adjust notifications, badges and previews in **System Settings → Notifications → Dots Only**. Notifications are not delivered after you quit the app.

**Context chip status and TXT attachments (0.1.6).** Kept context chips show what will be attached next, such as `3 new lines` or `Unchanged`. If Dots Only can’t check safely ahead of time, it checks when you send. Text copied from Obsidian or Zed that exceeds 12,000 characters is prepared as a TXT attachment instead of being truncated. The file is uploaded only when you send, and you can remove its chip with **×** before sending.

### Example: Bringing in a note

**1. Pick the app.** Open Apple Notes, then choose **Notes · Add** from the **Add App Context** menu.

<img src="images/app-context-picker.png" width="330" alt="App context picker showing Notes · Add">

**2. Review the context.** Click the **Notes** chip below the message box to preview the captured text. Hover over the chip to see its source and what was captured.

<img src="images/notes-context-chip.png" width="760" alt="The full Dots Only window with a Notes context chip and its hover tooltip">

When you send your message, the app name and captured text appear below your question, like this:

```text
[Notes]
메모에 작성된 글 가져오기
```

### Ask your Dot to use a subagent (0.1.1)

Subagents are optional. With the control set to **Off**, your message does not include a delegation request.

1. Click **Off** next to the Switch Dot button to open **Use a Subagent**.
2. Choose **Auto** to let your Dot pick a setup for the task, or choose a model and then a reasoning effort.
3. Send your question. Dots Only adds the delegation request below it and includes any app context you attached in the same message. The control returns to **Off** once sending is confirmed.

Dots Only does not run subagents itself. Delegation and model availability depend on the connected Dot. **Refresh Models** updates the local list when your Dot can access this Mac.

## Apps you can add (11)

| Category | Apps |
| --- | --- |
| Terminals | Terminal, iTerm2 |
| Writing and documents | TextEdit, Obsidian, Notion, Apple Notes, Microsoft Word |
| Development | Xcode, Zed, Android Studio, Script Editor |

This list includes only apps whose context capture was tested on macOS. The picker shows only installed apps. What Dots Only can read depends on the app and editor mode: in some apps, it may only get the text that's visible on screen. Check the preview before sending.

I'd like to add more apps. If there's one you'd like to see, or if context capture isn't working as expected, please open a [GitHub issue](https://github.com/charliehotel/dots-only/issues). Include the app name and what screen or text you were trying to capture.

## Requirements

Requires macOS 14 or later. The source code and build script are not included in the distribution.

Dots Only is an unofficial macOS app that works with the Dot in your existing ChatGPT account.
