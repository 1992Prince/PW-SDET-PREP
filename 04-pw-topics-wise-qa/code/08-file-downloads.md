# Playwright - Download File to a Specific Folder

## Strategy

- By default, Playwright downloads files into a **temporary folder**.
- If you want to keep the file permanently, use **`download.saveAs()`**.
- Always register the **download listener before clicking** the download button.
- Wait for the download event using **`page.waitForEvent('download')`**.
- Perform the action that starts the download.
- Get the **Download** object.
- Decide the folder where you want to save the file.
- Use **`download.saveAs(path)`** to save the file permanently.
- You can:
  - Give your own custom file name.
  - Use **`download.suggestedFilename()`** to keep the original server file name.
- After `saveAs()`, the file will be available in your specified project folder.

---

## Flow

```
Register download listener
          ↓
Click Download button
          ↓
Wait for Download object
          ↓
Choose destination folder
          ↓
download.saveAs(path)
          ↓
File saved permanently
```

---

## Example

```ts
import { test, expect } from '@playwright/test';

test("TC002 — Download File Event and Save to Disk", async ({ page }) => {

  /**
   * Every time a file is downloaded, Playwright emits a "download" event.
   * By default, downloaded files are stored in a temporary folder.
   * https://playwright.dev/docs/downloads
   */

  await page.goto("https://rahulshettyacademy.com/upload-download-test/index.html");

  // STEP 1: Register the listener BEFORE triggering the download.
  // Otherwise, the download event may be missed.
  const downloadPromise = page.waitForEvent("download");

  // STEP 2: Trigger the download.
  await page.locator("#downloadButton").click();

  // STEP 3: Wait for the download event and get the Download object.
  const download = await downloadPromise;

  // STEP 4: Choose where to save the downloaded file.

  // Option 1: Give your own file name.
  // const downloadPath = "./src/testData/downloads/report.xlsx";

  // Option 2: Keep the same file name suggested by the server.
  const downloadPath = `./src/testData/downloads/${download.suggestedFilename()}`;

  /**
   * saveAs()
   * - Waits until the download is completed.
   * - Saves the file to the specified location.
   * - Throws an error if the download fails.
   */
  await download.saveAs(downloadPath);

  await page.waitForTimeout(5000);

});
```

---

# Important Methods

### `page.waitForEvent("download")`

- Waits for the next download event.
- Returns a **Download** object.
- Register it **before** clicking the download button.

Example

```ts
const downloadPromise = page.waitForEvent("download");
```

---

### `download.saveAs(path)`

- Saves the downloaded file to your desired folder.
- Waits until the download completes.
- Creates a permanent copy of the file.

Example

```ts
await download.saveAs("./downloads/report.xlsx");
```

---

### `download.suggestedFilename()`

- Returns the filename suggested by the server.
- Avoids hardcoding file names.

Example

```ts
const path = `./downloads/${download.suggestedFilename()}`;
```

---

# Revision Points

- Downloads are stored in a **temporary folder** by default.
- Use **`page.waitForEvent('download')`** before clicking.
- Click the download button.
- Get the **Download** object.
- Use **`download.saveAs()`** to save permanently.
- Use **`download.suggestedFilename()`** to keep the original file name.
- `saveAs()` waits until the download is completed.


