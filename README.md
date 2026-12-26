# claude-ui-kit

Designs for the visuals that Claude shows inside its messages, such as cards and tables. Each design is one CSS file, so Claude only has to type the content and not the styling.

| Design | What it is |
|---|---|
| `pr-card.css` | Pull requests grouped into colored sections by status |
| `review-card.css` | Review comments on a pull request, grouped into colored bands, with checkboxes, choices and the exact comment. Works together with the HTML and script of the skill that shows it |
| `findings-card.css` | Findings of a review, grouped into problems and improvements, each explained in full with the same choices under it. Works together with the HTML and script of the skill that shows it |

## Use a design

```html
<link rel=stylesheet href=https://cdn.jsdelivr.net/gh/RoeyApel/claude-ui-kit@1.5.0/pr-card.css>
<div class=pr-card><table>
<tr><th>PR<th>Repo<th>What it does<th>Status
<tr><th colspan=4 class=r>Needs you
<tr><td><a href=https://github.com/acme/my-app/pull/42>#42 Fix login crash</a><td>my-app<td>Stops the crash when the token expires<td><b class=r>CI failing</b> <small>lint</small>
</table></div>
```

Always link an exact version, so changing a design never affects something that already uses it.

## Add or change a design

1. Add a new `<name>.css`, with every rule under one class of the same name (`.pr-card`), and list it above. Keep all words in the HTML, never in the CSS, so they stay if the file doesn't load.
2. Commit, then create a new version tag: `git tag <version> && git push origin main <version>`. Never move an existing tag.
3. Update the version in whatever uses the design.

This repo is public: keep only styling here, never personal or project data.
