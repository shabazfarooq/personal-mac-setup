
# Jump to #

- [Install Chrome](#Install-Chrome)
- [System Preferences](#System-Preferences)
- [G9 Helper](#G9-Helper)
- [Setup Finder](#Setup-Finder)
- [Hammerspoon](#Hammerspoon)
- [Rectangle Pro](#Rectangle-Pro)
- [Karabiner Elements](#Karabiner-Elements)
- [Homebrew](#Homebrew)
- [Iterm2](#Iterm2)
- [Raycast](#Raycast)
- [Shottr](#Shottr)
- [ZoneShare](#ZoneShare)
- [App Store Apps](#AppStoreApps)
- [MonitorControl](#MonitorControl)
- [Setup GIT](#Setup-Git)
- [Obsidian](#Obsidian)
- [QMK (Keyboard)](#QMK)
- [VS Code](#VS-Code)
- [VS Code (Manual)](#VS-Code-Manual)
- [SF Development](#SF-Development)
- [Misc Apps](#Misc-Apps)
- [Switch Audio Source](#Switch-Audio-Source)











# Install Chrome #
##### Install chrome:
1. Download and install Chrome.
2. Sign in, all extensions available from the chrome app store will automatically install. Non-app store extensions will need to be installed manually
3. Chrome (top left menu bar) > uncheck "Warn Before Quitting"

##### Install extensions:
1. [SFDC Chrome Shortcuts](https://github.com/shabazfarooq/SFDC-Shortcuts-Chrome)
2. [SFDC-Search-Focus](https://github.com/shabazfarooq/SFDC-Search-Focus)

##### Extensions that will transfer over:
1. [Duplicate Tab Shortcut Key](https://chrome.google.com/webstore/detail/duplicate-tab-shortcut/klehggjefofgiajjfpoebdidnpjmljhb/related?hl=en)
2. [Salesforce Inspector Reloaded](https://chromewebstore.google.com/detail/salesforce-inspector-relo/hpijlohoihegkfehhibggnkbjhoemldh)
3. [Salesforce Log Inspector](https://chromewebstore.google.com/detail/salesforce-log-inspector/jebmhhcaiafpcjneboknfkmijegiihoe)
4. [Salesforce Navigator for Lightning](https://chromewebstore.google.com/detail/salesforce-navigator-for/pbjjdhghffpemcglcadejmkcpnpmlklh)
5. [Salesforce Toolkit](https://chromewebstore.google.com/detail/salesforce-toolkit/konbmllgicfccombdckckakhnmejjoei)
6. [Tab to Window/Popup - Keyboard Shortcut](https://chrome.google.com/webstore/detail/tab-to-windowpopup-keyboa/adbkphmimfcaeonicpmamfddbbnphikh/related?hl=en)

##### Tab to Window/Popup chrome extension, options:
- Keep full screen status (unselect)
- Resize Original Window (unselect)
- Focus: New
- Clone: On top

##### Following extensions, clear all the shortcuts:
- Salesforce Inspector Reloaded
- Salesforce Log Inspector

##### Following extensions, set these shortcuts:
- <img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/chrome-extensions/sfdc_shortcuts.png" width="60%" />
- <img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/chrome-extensions/duplicate_tab.png" width="60%" />
- <img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/chrome-extensions/salesforce_nav.png" width="60%" />
- <img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/chrome-extensions/salesforce_toolkit.png" width="60%" />
- <img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/chrome-extensions/tab_to_window.png" width="60%" />




# System Preferences #

##### Appearance >
- "Appearance": Dark
- "Show scroll bars": Always

##### Desktop & Dock >
- "Size": small-ish
- "Magnification": off
- "Minimize windows into applicaiton icon"
- "Automatically hide and show the Dock"
- uncheck "Show suggested and recent applicaitons in Dock"
- "Click wallpaper to show desktop" > "Only in Stage Manger"
- "Show Widgets" > uncheck "On Desktop"
- "Default web browser": Chrome
- Click the "Hot Corners" button, and disable all

##### Keyboard >
- "Key Repeat Rate": Fast
- "Delay Unil Repeat": Short
- Text Input > Edit > disable "Add period with double-spaces"
- "Keyboard Shortcuts..." button:
  - Spotlight > unselect "Show Finder search window"

##### Mouse >
- "Tracking speed": adjust to preference

##### Trackpad >
- "Tap to click"
- To Enable Three Finger Drag: Accessibility > Pointer Control > Trackpad Options... > Enable "User trackpad for dragging" > three finger drag




# G9-Helper #
1. Downlaod and install
2. Set Resolution: menu button > Samsung G9 57" > 4800x1350 (1.6x)




# Setup Finder #
##### General > 
- new finder window shows: Shabaz
- uncheck "Open folders in tabs instead of windows"

##### Tags >
- unselect all

##### Sidebar >
check: 
- Applications
- Desktop
- Documents
- Downloads
- shabaz

uncheck:
- recents
- recent tags

##### Advanced >
- “show all filename extensions”

##### Reorder side bar as follows:
- shabaz
- Applications
- Downloads
- Desktop
- Documents
- AirDrop

##### View > 
- check "Show Path Bar"
- click "View Show Options" > Sort By: "Name"


##### Create folders:
- workspace
- sf-workspace


# Hammerspoon #
1. Download and install
2. Open app and allow permissions
3. Click the taskbar icon and select "Preferences", and click "Enable Accessibility"
4. Click the taskbar icon and select "Open Config", add the following code:
```
--------------------------------------------------------------------------------
-- Mouse4 + Trackball = Scrolling
--------------------------------------------------------------------------------

-- HANDLE SCROLLING
local oldmousepos = {}
-- positive multiplier (== natural scrolling) makes mouse work like traditional scrollwheel
local scrollmult = 4 

-- The were all events logged, when using `{"all"}`
mousetap = hs.eventtap.new({0,3,5,14,25,26,27}, function(e)
  oldmousepos = hs.mouse.absolutePosition()
  local mods = hs.eventtap.checkKeyboardModifiers()
  local pressedMouseButton = e:getProperty(hs.eventtap.event.properties['mouseEventButtonNumber'])
  -- If OSX button 4 is pressed, allow scrolling
  local shouldScroll = 3 == pressedMouseButton

  if shouldScroll then
    local dx = e:getProperty(hs.eventtap.event.properties['mouseEventDeltaX'])
    local dy = e:getProperty(hs.eventtap.event.properties['mouseEventDeltaY'])
    local scroll = hs.eventtap.event.newScrollEvent({dx * scrollmult, dy * scrollmult},{},'pixel')
    scroll:post()

    -- put the mouse back
    hs.mouse.absolutePosition(oldmousepos)

    return true, {scroll}
  else
    return false, {}
  end
end)

mousetap:start()


--------------------------------------------------------------------------------
-- Mouse1 + Mouse5 = Paste
-- Mouse5 = Copy
--------------------------------------------------------------------------------

local types = hs.eventtap.event.types
local prop = hs.eventtap.event.properties.mouseEventButtonNumber

button5Tap = hs.eventtap.new({types.otherMouseDown, types.otherMouseUp}, function(e)
  if e:getProperty(prop) == 4 then
    if e:getType() == types.otherMouseDown then
      if hs.eventtap.checkMouseButtons()[1] then
        hs.eventtap.keyStroke({"cmd"}, "v", 0) -- left button held: paste
      else
        hs.eventtap.keyStroke({"cmd"}, "c", 0) -- otherwise: copy
      end
    end
    return true -- swallow the original click
  end
  return false
end)
button5Tap:start()


--------------------------------------------------------------------------------
-- COPY Notification
--------------------------------------------------------------------------------

local alertStyle = {
  strokeWidth = 2,
  strokeColor = { white = 1, alpha = 0.2 },
  fillColor   = { hex = "#1E1E2E", alpha = 0.9 },
  textColor   = { hex = "#A6E3A1", alpha = 1 },
  textSize    = 27,
  radius      = 8,
  padding     = 30
}

clipboardWatcher = hs.pasteboard.watcher.new(function(contents)
  if contents then
    hs.alert.show("Copied!", alertStyle, 0.8)
    hs.sound.getByName("Glass"):stop():play()
  end
end)
clipboardWatcher:start()
```
5. Click the taskbar icon and select reload config
6. Click the taskbar icon and select "Preferences":
- deselect "Show Dock Icon"
- deselect "Show Menu Icon"
- select "Launch Hammerspoon at Login" if not already selected




# Rectangle Pro #
1. Download and install
2. Enable permissions
3. Open app:
    - Keyboard Shortcuts >
        - Disable All
        - Maximize: `^1`
        - Last Third: `^6`
    - Custom >
        - New > New Size/Position:
            - Name: `Left`
            - Keyboard shortcut: `^4`
            - Position: `Custom Origin`
            - `x: 0, y: 0, W: 1321, H: 1320`
        - New > New Size/Position:
            - Name: `Center`
            - Keyboard shortcut: `^5`
            - Position: `Custom Origin`
            - `x: 1322, y: 0, W: 1878, H: 1320`
        - New > New Size/Position:
            - Name: `Bottom`
            - Keyboard shortcut: `^2`
            - Position: `Custom Origin`
            - `x: (blank), y: 0, W: (blank), H: 0.5`
        - New > New Size/Position:
            - Name: `Top`
            - Keyboard shortcut: `^3`
            - Position: `Custom Origin`
            - `x: (blank), y: 0.5, W: (blank), H: 0.5`
4. App Settings > Activate License (check email for key)


# Karabiner Elements #
1. Download and install
2. Open Karabiner-Elements and go to UI tab > (uncheck) Show icon in menu bar
3. Noridic Mouse Swap:
	- Devices tab > enable (Note: Mouse icon) 2.4G Wireless receiver (Nordic)
	- Simple Modifications > (Note: Mouse icon) 2.4G Wireless receiver (Nordic):
 	- mouse button2 to mouse button4
	- mouse button4 to mouse button2
6. Create JSON file with code below to add arrow keys: .config/karabiner/assets/complex_modifications/my_mods.json
7. Then go to "Complex Modifications" > Add predfined rule > select
	- "Right Command + IJKL arrows"
	- "Right Command + u/o to pageup/pagedown"
```
{
  "title": "Right Command + IJKL arrows",
  "rules": [
    {
      "description": "Right Command + IJKL arrows",
      "manipulators": [
        {
          "from": {
            "key_code": "i",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "up_arrow"
            }
          ],
          "type": "basic"
        },
        {
          "from": {
            "key_code": "j",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "left_arrow"
            }
          ],
          "type": "basic"
        },
        {
          "from": {
            "key_code": "k",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "down_arrow"
            }
          ],
          "type": "basic"
        },
        {
          "from": {
            "key_code": "l",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "right_arrow"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Right Command + u/o to pageup/pagedown",
      "manipulators": [
        {
          "from": {
            "key_code": "u",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "page_up"
            }
          ],
          "type": "basic"
        },
        {
          "from": {
            "key_code": "o",
            "modifiers": {
              "mandatory": [
                "right_command"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "page_down"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 0",
      "manipulators": [
        {
          "from": {
            "key_code": "right_command",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "0"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 1",
      "manipulators": [
        {
          "from": {
            "key_code": "u",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "7"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 2",
      "manipulators": [
        {
          "from": {
            "key_code": "i",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "8"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 3",
      "manipulators": [
        {
          "from": {
            "key_code": "o",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "9"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 4",
      "manipulators": [
        {
          "from": {
            "key_code": "j",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "4"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 5",
      "manipulators": [
        {
          "from": {
            "key_code": "k",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "5"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 6",
      "manipulators": [
        {
          "from": {
            "key_code": "l",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "6"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 7",
      "manipulators": [
        {
          "from": {
            "key_code": "m",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "1"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 8",
      "manipulators": [
        {
          "from": {
            "key_code": "comma",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "2"
            }
          ],
          "type": "basic"
        }
      ]
    },
    {
      "description": "Phone Style Numpad With Modifier 9",
      "manipulators": [
        {
          "from": {
            "key_code": "period",
            "modifiers": {
              "mandatory": [
                "left_command", "left_option"
              ],
              "optional": [
                "any"
              ]
            }
          },
          "to": [
            {
              "key_code": "3"
            }
          ],
          "type": "basic"
        }
      ]
    }
  ]
}
```


# Homebrew #
1. Install [Homebrew](https://brew.sh/)
2. brew install --cask font-meslo-lg-nerd-font


# Iterm2 #
1. Download and install Iterm 2
2. Settings:
	- General > Closing >
 		- uncheck all items
 	- Apperance > Tabs >
 		- select "Show tab bar even when there is only one tab"
		- unselect "Stetch tabs to fill bar"
	- Profile > General >
 		- Initial Directory: "Reuse previous sessions directory"
	- Profile > Text >
 		- Font: MesloLGL Nerd Font Mono
 		- Size: 14
	- Keys > Key Bindings >
 		- Move Tab Right: CTRL+SHIFT+PAGE UP
   		- Move Tab Left: CTRL+SHIFT+PAGE DOWN
		- Previous Tab: CMD+OPTION+LEFT
  		- Next Tab: CMD+OPTION+RIGHT
3. Edit/Create .zshrc (if it doesn't work, create .bashrc or .bash_profile)
```
##
##
## GENERAL
##
##

# Sublime alias
alias subl="/Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl"

# Converts: sf sobject describe --sobject IAMP__IAMP_Log__c | jq -r '.fields[]?.name'
# To: sf sobject describe --sobject IAMP__IAMP_Log__c | fieldNames
alias fieldnames="jq -r '.fields[]?.name'"


# Open the GIT PR for the current branch (exact /pull/<number>), or fall back to the compare page
gitpr() {
	# Try to open the existing PR
	if command -v gh >/dev/null 2>&1; then
		gh pr view --web 2>/dev/null && return 0
	fi

	# Fallback: open compare page (lets you create a PR)
	local repo branch opener
	repo="$(git remote get-url origin | sed -E 's#git@github.com:#https://github.com/#; s#\.git$##')"
	branch="$(git rev-parse --abbrev-ref HEAD)"
	# pick the right opener for your OS
	if [[ "$OSTYPE" == "darwin"* ]]; then opener="open"
	elif command -v xdg-open >/dev/null 2>&1; then opener="xdg-open"
	else opener="explorer.exe"
	fi

	"$opener" "${repo}/compare/${branch}?expand=1"
}


##
##
## PROMPT
##
##

## PROMPT Settings

# Allow colors
export CLICOLOR=1
# Color scheme (folder colors, etc)
export LSCOLORS=ExFxCxDxBxegedabagacad
# Allows for prompt history
export PROMPT_COMMAND="${PROMPT_COMMAND:+$PROMPT_COMMAND ;} history -n"
# Allows variables within prompt
setopt PROMPT_SUBST

# Colors
COLOR_DEF='%f'
COLOR_USR='%F{243}'
COLOR_DIR='%F{197}'
COLOR_GIT='%F{120}'
COLOR_SF='%F{39}'
COLOR_CCI='%F{214}'

## PROMPT Functions
git_prompt() {
  # Get current git repo name
  local repo_path=$(git rev-parse --show-toplevel 2>/dev/null) || return
  local repo=${repo_path##*/}

  # Get current git branch
  local branch=$(git symbolic-ref --short HEAD 2>/dev/null || git rev-parse --short HEAD 2>/dev/null)

  # Exit if both repo and branch are empty
  [[ -n "$repo" || -n "$branch" ]] || return

  # Echo formatted git info
  echo "${COLOR_GIT} ${repo:+$repo}${repo:+:}${branch}"
}

sf_prompt() {
  # Exit if not inside sf-workspace
  [[ $PWD != *sf-workspace* ]] && return

  # Get SFDC org
  local raw_org=$(sf config get target-org --json 2>/dev/null | jq -r '.result[0].value')

  # Strip org namespace (SalesforceBase__, VerunaCore__, etc)
  local sf_org=${raw_org#*__}

  # Echo org name if it exist
  if [[ -n "$sf_org" && "$sf_org" != "null" ]]; then
  echo "${COLOR_SF} \uf0c2 $sf_org"
  fi
}

base_prompt() {
  echo "${COLOR_USR}%n: ${COLOR_DIR}%~ ${COLOR_DEF}> "
}

final_prompt() {
  # load all prompts
  local g=$(git_prompt)
  local s=$(sf_prompt)
  local b=$(base_prompt)

  # If git OR sf: git_prompt sf_prompt NEWLINE base_prompt
  if [[ -n $g || -n $s ]]; then
    print -r -- "$g$s"$'\n'"$b"
  # Else: base_prompt
  else
    print -r -- "$b"
  fi
}

## PROMPT Display
export PROMPT='$(final_prompt)'
```




# Raycast #
1. Download and install Raycast
  - Set Raycast keymap to: cmd+space
  - Change spotlight keymap to: alt+space: 
      System Settings > Keyboard > Keyboard Shortcuts > Spotlight





# Shottr #
1. Download and install Shottr
2. Disable apple screenshot shortcuts:
    - System Settings > Keyboard > Keyboard Shortcuts > Screenshots > uncheck all
3. Settings > General
    - Screenshots folder: "Screenshots" folder in home dir
    - Launch at startup
    - "After Screenshot" (uncheck) Show, (check) Copy, (check) Save
4. Settings > Hotkeys
    - clear all
    - Full screenshot: `cmd+shift+3`
    - Area screenshot: `cmd+shift+4`
    - Scrolling screenshot: `cmd+shift+5`




# ZoneShare #
1. Download and install ZoneShare *(Download as .DMG, not from AppStore)*
2. Enable permissions
3. select "Preview Window"
4. select menu icon > "get pro version"
    - Enter key (you can get this from email or by going to settings > about > license customer portal)
5. select menu icon > custom > start mirror > adjust to middle window






# AppStoreApps #

App Store > (Bottom Left) click Shabaz Farooq >

1.  Capslocker
	- Menu Icon > Preferences:
	- check: Start at Login
 	- check: Play sounds
	- check: Use colored CapsLock status icon
	- check: reverse colors
2. BorderMe
	- Open app
	- Menu Icon > 
		- check: Start automatically at login
		- uncheck: Animate border
		- Thickness: 2
		- Corder Radius: 15.0
		- Animation speed: 0
3. Hidden Bar
	- Open app
	- General > 
		- check: Start Hidden Bar when i log in
		- uncheck: Show preferences on launch
4. Xcode
5. Apple Developer
6. Numbers
7. Pages
8. Keynote

# MonitorControl #
1. Install [MonitorControl](https://github.com/MonitorControl/MonitorControl/releases)
2. System Settings > Privacy & Security > Accessibility > check MonitorControl
3. Dock Icon > Settings > General > Start at Login
4. System Settings > Keyboard > Keyboard Shortcuts > Mission Control > (uncheck) "Show Desktop" - F11
5. Monitor Control Settings > Keyboard >
    - Brightness and Contrast: "Custom keyboard shortcuts"
      - `Decrease: F1`
      - `Increase: F2`
    - Volume control (DDC only): "Custom keyboard shortcuts"
      - `Decrease: F11`
      - `Increase: F12`
      - `Mute:     F10`

# Setup GIT #
Note: using google authenticator app

1. Run commands:
```
git config --global user.name "Your Name"
git config --global user.email you@example.com
```
2. Go to github.com → Settings → Developer Settings → Personal Access Token → Tokens (classic) → Generate New Token → Fill out form → Generate Token → Copy the generated token
4. Do a test commit of anything, and use the token instead of password

# Obsidian #
1. Install Obsidian

2. Navigate to ./Documents and pull obsidian-vault from git

3. Open Obsidian, and open vault folder as ./Documents/obsidian-vault

4. (if not already pulled from git) Create file with the following: ./Documents/obsidian-vault/.obsidian/snippets/snippet1.css
```
:root {
  --green2: #37b6b4;
  --blue2: #61afee;
  --red2: #f17171;
  --yellow2: #ffc64c;
  --orange2: #fe8545;
  --purple2: #9d8dff;

  --active-file-color: #008cff;
}

body {
  --nav-item-color: #A0A0A0 !important;
  --nav-item-color: #DDD !important;
  --nav-item-background-active: #00000021 !important;
  --nav-item-padding: 5px;
  --nav-item-color-active: var(--active-file-color) !important;

  --inline-title-color: var(--active-file-color);
  --tab-text-color-focused-active-current: var(--active-file-color) !important;

  --inline-title-size: 23px;

  --h1-color: var(--red2);
  --h2-color: var(--red2);
  --h3-color: var(--red2);
  --h4-color: var(--red2);
  --h5-color: var(--red2);
  --h6-color: var(--red2);

  --h1-weight: 500;
  --h2-weight: 500;
  --h3-weight: 500;
  --h4-weight: 500;
  --h5-weight: 500;
  --h6-weight: 500;

  --bold-weight: 500;
  --bold-color: var(--purple2);
  --list-spacing: 5px;

  --nav-collapse-icon-color: #999;
  --nav-item-size: 14px;
}


/* Heading styling */
.mod-cm6 .cm-editor .HyperMD-header, 
.markdown-reading-view .markdown-preview-section :is(h1,h2,h3,h4,h5,h6) {
  padding-top: 30px !important;
}


/* Nav Vault Title */
.nav-folder-title-content:first-of-type {
  color: #555;
  padding-bottom: 5px;
  margin-bottom: 5px;
  text-transform: uppercase;
  
  display: block;
  width: 100%;
  border-bottom: 1px dotted #FFFFFF20;
}


/* Nav Folder Colors */
.nav-folder-title-content {
  font-weight: 500;
}


/* Table Styling */
th {  
  color: var(--green2) !important;
  background-color: #00000033 !important;
}

tr:nth-child(even) {
  background-color: Lightgreen !important;
  background-color: #FFFFFF09 !important;
}
```

5. Configure settings:

**Editor**
- *Disable* readable line length
- *Enable* Spellcheck
- Tab indent size = 2

**File Links**
- Default location for new notes: Same folder as current file
- Default location for new attachments: In the folder specified below: 0 - Files & Images

**Appearance**
- accent color: #4C79CD
- theme: Atom (install)
- enable snippet1
- disable Show title bar

**Install community plugins:**
- Quick Switcher++
- Pane Relief
- Code Editor Shortcuts
- File Color
- Advanced New File
- Open In New Tab
- Sequence Hotkeys
- Chorded Hotkeys

**Set Hotkeys**
- Toggle checkbox status: blank
- Code Editor Shortcuts: Join Lines: blank
- Set as heading 5: cmd+shift+b
- Command palette: Open command palette: cmd+shift+p
- Quick Switcher++: Open in standard mode: cmd+p
- Move line up: cmd+ctrl+up
- Move line down: cmd+ctrl+down
- Table: Add row above: cmd+shift+enter
- Table: Add row below: cmd+enter
- Insert markdown link: blank
- Graph view: Open graph view: blank
- Delete paragraph: blank
- Delete current file: cmd+shift+backspace
- Advanced new file: Create note in new tab: cmd+option+n
- Navigate back: blank
- Navigate forward: blank
- Pane Relief: Cycle to next tab in this window: cmd+option+right
- Pane Relief: Cycle to previous tab in this window: cmd+option+left
- Code Editor Shortcuts: Insert line below: blank

**Chorded hotkeys**

add cord: 
```
\
```

```
---

```

```
Text
```
<img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/obsidian1/chord01.png" width="60%" />

**Sequence Hotkeys**
- Toggle left sidebar: cmd+k cmd+j
- *Note, if the above doesnt work try:* ~/Documents/obsidian-vault/.obsidian/plugins/obsidian-sequence-hotkeys/data.json:
```
{
  "hotkeys": [
    {
      "command": "app:toggle-left-sidebar",
      "chords": [
        "M-K",
        "M-J"
      ]
    }
  ]
}
```




**File Color**
- Blue: 92/124/255
- Folder Default: 221/221/221
- Green: 55/182/180
- Red: 248/84/84
- Yellow: 255/198/76
- Orange: 254/133/69
- Purple: 157/141/255
- Black: 84/84/84


# QMK # 
1. Go to [personal qmk repo](https://github.com/shabazfarooq/qmk_firmware)
	- hit "Sync Fork"
	- clone to workspace/
	- qmk setup -H ~/workspace/qmk_firmware
2. Install [QMK](https://docs.qmk.fm/newbs_getting_started)
3. Install [QMK Toolbox](https://github.com/qmk/qmk_toolbox) (install from "Installer" not brew)
4. To make changes/flash the keymap:
	- Open qmk_firmware/personal_notes.txt for more details


# VS Code #
1. Install VS Code
2. Setup terminal command
  - Open VS Code > CMD + Shift + P > Shell Command: install 'code command in PATH
3. Go to settings > sign in via Github to sync settings/extensions
4. View > uncheck: Show Minimap

# SF Development #
1. Install [SF Cli Tool](https://developer.salesforce.com/tools/salesforcecli)
2. mkdir sf-workspace
3. Install [JDK](https://www.oracle.com/java/technologies/downloads/#jdk25-mac)
4. If VS gives an error for code-analyzer: sf plugins install code-analyzer


# Misc Apps #
1. Install ChatGPT
2. Install [noTunes](https://github.com/tombonez/noTunes)
3. brew install node
4. ColorSlurp

# Switch-Audio-Source #
1. brew install switchaudio-osx
2. Open Apple Shortcuts and create the following shortcuts:

```
# Switch to Headset
SwitchAudioSource -t output -s "Plantronics Blackwire 5220 Series" && SwitchAudioSource -t input -s "Plantronics Blackwire 5220 Series"
```
<img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/sound-notifications/headset.png" width="60%" />


```
# Switch to Speakers
SwitchAudioSource -t output -s "MacBook Pro Speakers" && SwitchAudioSource -t input -s "Logitech BRIO"
```
<img src="https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/sound-notifications/speakers.png" width="60%" />
















---
# Deprecated #
# Deprecated #
# Deprecated #
# Deprecated #
# Deprecated #
# Deprecated #
# Deprecated #
---


##### Display >
- Advanced > Show resolutions as list
- LG Monitor: 3008x1269


# App Store Apps #
2. Magnet
	- Open app and enable permissions
 	- Menu Icon > Settings:
 	- check: Synchronize settings via iCloud
  	- check: Add Mgnet to login items
   	- Commands >
   	- Left: ^2
   	- Right: ^3
   	- Maximize: ^1

# Alfred #
1. Download and install Alfred
  - Set alfred keymap to: cmd+space
  - Change spotlight keymap to: alt+space: 
      System Settings > Keyboard > Keyboard Shortcuts > Spotlight

# Setup Binary Folder #
```
mkdir /usr/local/bin
sudo chown -R $(whoami) /usr/local/bin
```

# SFDC Dev Tools #

##### Install ant:
1. Install [Homebrew](https://brew.sh/)
2. Install ant: brew install ant
3. Download [Force Migration Tool](https://developer.salesforce.com/docs/atlas.en-us.daas.meta/daas/forcemigrationtool_install.htm)
4. Unzip Force Migration Tool and copy ant-salesforce.jar to: /opt/homebrew/Cellar/ant/1.10.9/libexec/lib

##### Install force-cli:
1. Install [force-cli](http://force-cli.herokuapp.com/) to /usr/local/bin
(chmod +x the force file)

##### Install fforce:
1. git clone [fforce](https://github.com/shabazfarooq/fforce-go) to /usr/local/bin
2. Sublime Text > Tools > Build System > New Build System (Save file as "fforce")
```
{
  "cmd": ["fforce build $folder $file $file_extension"],
  "shell": true
}
```
##### Sublime SFDC Syntax Highlighting:
1. git clone [SFDC-Syntax](https://github.com/shabazfarooq/SFDC-Syntax) to ~/Library/Application Support/Sublime Text 3/Packages/
2. Open a .cls and .pages file in Sublime, and on the bottom right select syntax, then select "Open all with current selection as..." and select SFDC-Syntax > Apex/VisualForce

    
# BetterTouchTool #
1. Download and install BetterTouchTool
1. Settings > Basic: select "Launch BetterTouchTool on startup"
2. Settings > User Interface: unselect "Show Menubar icon"
1. Setup keyboard shortcuts:
![alt text](https://github.com/shabazfarooq/personal-mac-setup/blob/master/images/BTT/BTT_KB2.png "")


# Sublime Text #
1. Downoad and install Sublimetext3
2. Install [Package Control](https://packagecontrol.io/installation)
3. Setup preferences.sublime-settings
```
{
  "scroll_past_end": true,
  "open_files_in_new_window": false,
  "added_words":
  [
    "salesforce",
    "https",
    "Ctrl",
    "Preorder",
    "Inorder",
  ],
  "auto_close_tags": false,
  "auto_match_enabled": false,
  "caret_extra_bottom": 3,
  "caret_extra_top": 3,
  "caret_extra_width": 2,
  "color_scheme": "Packages/Agila Theme/Agila Oceanic Next.tmTheme",
  "draw_white_space": "all",
  "file_exclude_patterns":
  [
    "*meta.xml",
    "*sublime*"
  ],
  "folder_exclude_patterns":
  [
    ".svn"
  ],
  "font_size": 15,
  "highlight_modified_tabs": true,
  "ignored_packages":
  [
    "Vintage",
  ],
  "ignored_words":
  [
    "",
    "12x",
    "4x",
    "Accessor",
    "Deserialize",
    "Managehire",
    "Queueable",
    "Sobject",
    "Timeslots",
    "Upsert",
    "Vue",
    "app",
    "callout",
    "deserialize",
    "editablity",
    "js",
    "picklist",
    "tbd",
    "updateable",
    "workflow",
  ],
  "indent_guide_options":
  [
    "draw_normal",
    "draw_active"
  ],
  "preview_on_click": false,
  "rulers":
  [
    80,
    100
  ],
  "show_full_path": true,
  "spell_check": true,
  "tab_size": 2,
  "theme": "Agila.sublime-theme",
  "theme_agila_sidebar_small": true,
  "translate_tabs_to_spaces": true,
  "index_files": true,
}

```

##### Install Plugins: Package Control: Install Package >
1. "Agila theme"
Add to preferences:
```
  "theme": "Agila.sublime-theme",
  "color_scheme": "Packages/Agila Theme/Agila Oceanic Next.tmTheme",
  "theme_agila_sidebar_small": true

```
2. "Clipboard Diff"
3. "Pretty JSON"
4. Install MoveTab, then Setup keyboard shortcuts, click "Sublime Text", "Settings", "Key Bindings":
```
[
  {
    "keys": [
      "ctrl+shift+pageup"
    ],
    "command": "move_tab",
    "args": {
      "position": "-1"
    }
  },
  {
    "keys": [
      "ctrl+shift+pagedown"
    ],
    "command": "move_tab",
    "args": {
      "position": "+1"
    }
  },
  {
    "keys": ["super+k", "super+j"],
    "command": "toggle_side_bar"
  }
]
```


---
# VS Code Manual #
# VS Code Manual #
# VS Code Manual #
# VS Code Manual #
# VS Code Manual #
# VS Code Manual #
# VS Code Manual #
---

Extensions:
- https://marketplace.visualstudio.com/items?itemName=Atishay-Jain.All-Autocomplete
- https://marketplace.visualstudio.com/items?itemName=wraith13.file-path-bar
- https://marketplace.visualstudio.com/items?itemName=sleistner.vscode-fileutils
- https://marketplace.visualstudio.com/items?itemName=vincaslt.highlight-matching-tag
- https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow
- https://marketplace.visualstudio.com/items?itemName=ryuta46.multi-command
- https://marketplace.visualstudio.com/items?itemName=LesGrieve.paste-indent
- https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode
- https://marketplace.visualstudio.com/items?itemName=earshinov.simple-alignment
- https://marketplace.visualstudio.com/items?itemName=tal7aouy.theme


Settings
```
{
	"[javascript]": {
		// "editor.defaultFormatter": "esbenp.prettier-vscode"
	},
	"codeium.enableConfig": {
		"*": true,
		"apex": true
	},
	"editor.autoClosingBrackets": "never",
	"editor.autoClosingComments": "never",
	"editor.autoClosingQuotes": "never",
	"editor.fontSize": 14,
	// Matching bracket guides
	"editor.guides.bracketPairs": "active",
	"editor.inlineSuggest.edits.experimental.enabled": false,
	"editor.inlineSuggest.enabled": true,
	"editor.linkedEditing": true, // xml tag highlights
	"editor.renderWhitespace": "all",
	"editor.rulers": [
		80,
		100
	],
	"editor.selectionHighlight": true,
	"editor.tabSize": 2,
	"explorer.confirmDelete": false,
	"extensions.ignoreRecommendations": true,
	"extensions.showRecommendationsOnlyOnDemand": true,
	"filePathBar.statusBarAlignment": "left",
	"files.exclude": {
		"": true
	},
	"html.autoClosingTags": false,
	// the same colors as above but more visible
	"indentRainbow.colors": [
		"rgba(255,255,64,0.3)",
		"rgba(127,255,127,0.3)",
		"rgba(255,127,255,0.3)",
		"rgba(79,236,236,0.3)"
	],
	// Using the light mode
	"indentRainbow.indicatorStyle": "light",
	// we use a simple 1 pixel wide line
	"indentRainbow.lightIndicatorStyleLineWidth": 1,
	"multiCommand.commands": [
		// "when": "resourceExtname != '.apex' && resourceExtname != '.soql'"
		{
			"command": "multiCommand.SFDXDeploySource",
			"sequence": [
				"workbench.panel.output.focus",
				"workbench.action.focusActiveEditorGroup",
				"sf.deploy.current.source.file"
			]
		},
		// "when": "resourceExtname == '.apex'"
		{
			"command": "multiCommand.SFDXExecuteApex",
			"sequence": [
				"workbench.action.focusActiveEditorGroup",
				"workbench.panel.output.focus",
				"workbench.action.focusActiveEditorGroup",
				"sf.anon.apex.execute.document"
			]
		}
	],
	"salesforcedx-vscode-core.retrieve-test-code-coverage": true,
	"search.useIgnoreFiles": false,
	"security.workspace.trust.enabled": false,
	"security.workspace.trust.untrustedFiles": "open",
	"terminal.integrated.shellIntegration.enabled": false,
	"window.commandCenter": false,
	"window.title": "${rootName}",
	"workbench.activityBar.location": "top",
	"workbench.colorCustomizations": {
		/* Selections */
		"editor.selectionBackground": "#677696a8",
		"editor.selectionHighlightBackground": "#ffcc00dd",
		/* Active Tab */
		"tab.activeBackground": "#3b4568"
	},
	"workbench.colorTheme": "Theme Flat",
	"workbench.editor.enablePreview": false,
	"workbench.notifications.centered": true,
	"workbench.startupEditor": "none",
	"editor.minimap.enabled": false,
	"github.copilot.enable": {
		"*": false,
		"plaintext": false,
		"markdown": false,
		"scminput": false
	},
	"raspberry-pi-pico.python3Path": "/opt/homebrew/bin/python3",
	"files.associations": {
		"*.json": "jsonc"
	}
}
```

Keyboard shortcuts
```
// Place your key bindings in this file to override the defaults
[
	{
		"command": "-workbench.view.debug",
		"key": "shift+cmd+d",
		"when": "viewContainer.workbench.view.debug.enabled"
	},
	{
		"command": "editor.action.copyLinesDownAction",
		"key": "shift+cmd+d",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "-editor.action.copyLinesDownAction",
		"key": "shift+alt+down",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "workbench.action.toggleSidebarVisibility",
		"key": "cmd+k cmd+j"
	},
	{
		"command": "-workbench.action.toggleSidebarVisibility",
		"key": "cmd+b"
	},
	{
		"command": "-editor.unfoldAll",
		"key": "cmd+k cmd+j",
		"when": "editorTextFocus && foldingEnabled"
	},
	{
		"command": "workbench.action.moveEditorLeftInGroup",
		"key": "ctrl+shift+pageup"
	},
	{
		"command": "-workbench.action.moveEditorLeftInGroup",
		"key": "cmd+k shift+cmd+left"
	},
	{
		"command": "workbench.action.moveEditorRightInGroup",
		"key": "ctrl+shift+pagedown"
	},
	{
		"command": "-workbench.action.moveEditorRightInGroup",
		"key": "cmd+k shift+cmd+right"
	},
	{
		"command": "-editor.toggleFold",
		"key": "cmd+k cmd+l",
		"when": "editorTextFocus && foldingEnabled"
	},
	{
		"command": "editor.action.transformToLowercase",
		"key": "cmd+k cmd+l"
	},
	{
		"command": "editor.action.moveLinesDownAction",
		"key": "ctrl+cmd+down",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "-editor.action.moveLinesDownAction",
		"key": "alt+down",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "editor.action.moveLinesUpAction",
		"key": "ctrl+cmd+up",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "-editor.action.moveLinesUpAction",
		"key": "alt+up",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "editor.action.transformToUppercase",
		"key": "cmd+k cmd+u"
	},
	{
		"command": "sf.org.open",
		"key": "cmd+o cmd+u"
	},
	{
		"command": "editor.action.blockComment",
		"key": "shift+cmd+/",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "-editor.action.blockComment",
		"key": "shift+alt+a",
		"when": "editorTextFocus && !editorReadonly"
	},
	{
		"command": "extension.paste-indent",
		"key": "shift+cmd+v"
	},
	{
		"command": "editor.action.duplicateSelection",
		"key": "shift+alt+d"
	},
	{
		"command": "-aichat.newchataction",
		"key": "cmd+l"
	},
	{
		"command": "expandLineSelection",
		"key": "cmd+l",
		"when": "textInputFocus"
	},
	{
		"command": "-expandLineSelection",
		"key": "cmd+p",
		"when": "textInputFocus"
	},
	{
		"command": "-extension.prettyJSON",
		"key": "alt+cmd+m"
	},
	{
		"command": "workbench.action.openLastEditorInGroup",
		"key": "cmd+0"
	},
	{
		"command": "workbench.action.openEditorAtIndex1",
		"key": "cmd+1"
	},
	{
		"command": "workbench.action.openEditorAtIndex2",
		"key": "cmd+2"
	},
	{
		"command": "workbench.action.openEditorAtIndex3",
		"key": "cmd+3"
	},
	{
		"command": "workbench.action.openEditorAtIndex4",
		"key": "cmd+4"
	},
	{
		"command": "workbench.action.openEditorAtIndex5",
		"key": "cmd+5"
	},
	{
		"command": "workbench.action.openEditorAtIndex6",
		"key": "cmd+6"
	},
	{
		"command": "workbench.action.openEditorAtIndex7",
		"key": "cmd+7"
	},
	{
		"command": "workbench.action.openEditorAtIndex8",
		"key": "cmd+8"
	},
	{
		"command": "workbench.action.openEditorAtIndex9",
		"key": "cmd+9"
	},
	{
		"command": "workbench.action.focusFirstEditorGroup",
		"key": "ctrl+1"
	},
	{
		"command": "workbench.action.focusSecondEditorGroup",
		"key": "ctrl+2"
	},
	{
		"command": "workbench.action.focusThirdEditorGroup",
		"key": "ctrl+3"
	},
	{
		"command": "composerMode.agent",
		"key": "cmd+i"
	},
	{
		"command": "multiCommand.SFDXDeploySource",
		"key": "cmd+b",
		"when": "resourceExtname != '.apex' && resourceExtname != '.soql'"
	},
	{
		"command": "sf.data.query.selection",
		"key": "cmd+b",
		"when": "resourceExtname == '.soql'"
	},
	{
		"command": "workbench.action.terminal.toggleTerminal",
		"key": "cmd+j",
		"when": "terminal.active"
	},
	{
		"command": "-workbench.action.terminal.toggleTerminal",
		"key": "ctrl+`",
		"when": "terminal.active"
	},
	{
		"command": "-workbench.action.togglePanel",
		"key": "cmd+j"
	},
	{
		"command": "sf.anon.apex.execute.document",
		"key": "cmd+b",
		"when": "resourceExtname == '.apex'"
	},
	{
		"command": "workbench.action.focusActiveEditorGroup",
		"key": "alt+cmd+j"
	},
	{
		"command": "-workbench.action.openSettings",
		"key": "cmd+,"
	},
	{
		"command": "workbench.action.openSettingsJson",
		"key": "cmd+,"
	},
	{
		"command": "workbench.action.openGlobalSettings",
		"key": "shift+cmd+,"
	},
	{
		"command": "workbench.action.togglePanel",
		"key": "ctrl+`"
	},
	{
		"key": "shift+cmd+c",
		"command": "workbench.view.extension.metadata"
	},
	{
		"key": "ctrl+cmd+j",
		"command": "editor.action.formatDocument",
		"when": "editorHasDocumentFormattingProvider && editorTextFocus && !editorReadonly && !inCompositeEditor"
	},
	{
		"key": "shift+alt+f",
		"command": "-editor.action.formatDocument",
		"when": "editorHasDocumentFormattingProvider && editorTextFocus && !editorReadonly && !inCompositeEditor"
	}
]
```