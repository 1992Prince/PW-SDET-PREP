
# Playwright - Handle Dialogs

## What are Dialogs?

Dialogs are browser popups that block user interaction until they are handled.

### Types of Dialogs

- **Alert** → Shows a message with **OK** button.
- **Confirm** → Shows **OK** and **Cancel** buttons.
- **Prompt** → Accepts user input with **OK** and **Cancel**.
- **BeforeUnload** → Appears when leaving a page with unsaved changes.

> **By default, if you don't handle a dialog in Playwright, it is automatically dismissed.**

---

# Dialog Methods

| Method                    | Purpose                                                                        |
| ------------------------- | ------------------------------------------------------------------------------ |
| `dialog.accept()`       | Clicks**OK**                                                             |
| `dialog.accept("text")` | Enters text (Prompt) and clicks**OK**                                    |
| `dialog.dismiss()`      | Clicks**Cancel**                                                         |
| `dialog.message()`      | Returns the dialog message                                                     |
| `dialog.type()`         | Returns the dialog type (`alert`, `confirm`, `prompt`, `beforeunload`) |
| `dialog.defaultValue()` | Returns the default value of a prompt                                          |

---

# Best Practice

Usually, we **don't register a listener for every dialog** in a test.

Instead, handle **one expected dialog at a time** using `page.waitForEvent("dialog")`.

### Flow

```
Wait for dialog event
        ↓
Perform action (Click)
        ↓
Get Dialog object
        ↓
Accept / Dismiss / Read Message
```

### Example

```ts
// Register listener before clicking
const dialogPromise = page.waitForEvent("dialog");

// Action that opens the dialog
await page.locator("#deleteBtn").click();

// Get Dialog object
const dialog = await dialogPromise;

// Read message
console.log(dialog.message());

// Accept dialog
await dialog.accept();
```

---

# Handle Multiple Dialogs

If multiple dialogs may appear during the test, use a page-level event listener.

```ts
page.on("dialog", async (dialog) => {
    console.log(dialog.message());
    await dialog.accept();
});
```

Stop listening when it's no longer needed.

```ts
page.off("dialog", listener);
```

> `page.on()` listens to **every** dialog until removed using `page.off()`.
