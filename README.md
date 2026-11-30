# Tasqs Quick Add

A browser extension that adds a task to [Tasqs](https://tasqs.com) from any web page, without leaving it.

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/tasqs-quick-add/obdjfhbpneocbjomobholklbhafphbao)** · free on every Tasqs plan · MIT licensed

This repository is the complete source of the published extension. It is here so you can see exactly what the extension does before you install it, and build it yourself if you want to.

## What it does

- **Toolbar button**, or `Alt+Shift+T`: opens Quick Add. The page's title and link come along, and text you had selected can become the description.
- **Right-click → Add to Tasqs** on selected text, a link, or the page.
- **Address bar**: type `tq`, a space, the task, and press Enter. It saves without opening anything.
- **Badge**: the toolbar icon shows how many tasks are due today (or what is left on your Shortlist). Blank at zero, and it can be turned off.

Type the way you would say it. `call dentist tomorrow #errands @Personal !high` becomes a task with a due date, a tag, a list and a priority.

## What it can and cannot see

- **It reads a page only when you invoke it**, and then only that tab's title, address and selected text. There is no content script and no `tabs` permission, so nothing runs on the pages you browse.
- **It talks to one host, `tasqs.com`.** No analytics, no third parties, no remote code. Everything it runs is in this repository.
- **Its access to your account is narrow.** Sign-in is OAuth 2.1 with PKCE. The token it receives can only **add tasks** and **read today's counts**. It cannot read, edit or delete your tasks. It appears under Connected apps in your Tasqs profile, where you can revoke it at any time.
- **Saving never depends on the AI.** If your monthly AI allowance is used up, the task still saves exactly as typed.

### Permissions, and why each is there

| Permission | Why |
|---|---|
| `activeTab`, `scripting` | Read the title, address and selected text of the tab you invoke Quick Add on, at that moment only. |
| `contextMenus` | The right-click entries. |
| `omnibox` | The `tq` address-bar keyword. |
| `alarms` | Refresh the badge every 15 minutes. Turning the badge off stops the requests. |
| `storage` | Keep your sign-in token and preferences on your device. |
| `identity` | Open the sign-in window. |
| Host `https://tasqs.com/*` | The Tasqs API. No other host. |

### Check it yourself

- `manifest.json` lists every permission and has no `content_scripts` entry.
- Every network request is made from `src/api.js` and `src/auth.js`, and every one goes to `BASE_URL` in `src/config.js`.
- The only page access is a single `chrome.scripting.executeScript` call in `src/popup.js`, which reads the current selection when you open the popup.
- It calls three endpoints, `POST /v1/capture`, `GET /v1/me/summary` and `POST /oauth/token`, and opens the Tasqs sign-in page (`/oauth/authorize`) in a browser-managed window. The first two are documented at [tasqs.com/api-documentation.php#quick-add](https://tasqs.com/api-documentation.php#quick-add).

## Source layout

```
manifest.json        Manifest V3
src/config.js        the Tasqs address, the public client id, the scopes
src/auth.js          sign-in (PKCE), token refresh, sign-out
src/api.js           the API calls; one retry after a token refresh
src/hint.js          the preview chips shown as you type (local, no network)
src/omnibox.js       the address-bar suggestion text
src/badge.js         the badge: what it counts and how it is drawn
src/background.js    service worker: context menus, address bar, badge timer, sign-in window
src/popup.*          the Quick Add popup
src/options.*        settings: account, badge
test/run.mjs         tests for the parts that can run outside a browser
scripts/build.mjs    builds the packages in dist/
```

`scripts/` and `store/` also hold a few tools and notes we use to prepare the store listing. They are not part of the extension.

## Run it from source

1. Clone this repository.
2. In Chrome, open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked** and pick this folder.
3. Click the Tasqs icon and sign in with your own Tasqs account.

The `key` in `manifest.json` gives a copy loaded this way a fixed extension id, which Tasqs already accepts for sign-in, so no setup is needed on your side.

```
node test/run.mjs        # run the tests
node scripts/build.mjs   # build dist/chrome.zip and dist/firefox.zip
```

The store package is the same source with the `key` line removed; the Chrome Web Store assigns its own id.

## Browsers

Built for Chrome (Manifest V3). The code is written to be Firefox-compatible and the build produces a Firefox package, but it is not yet listed for Firefox.

## Questions and problems

Open an issue here, or write to us through [tasqs.com/contact.php](https://tasqs.com/contact.php). For a security concern, see [tasqs.com/security.php](https://tasqs.com/security.php).

## Licence

MIT. See `LICENSE`.
