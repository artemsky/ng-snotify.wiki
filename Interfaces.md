* [SnotifyConfig](#snotifyconfig)
* [SnotifyOptions](#snotifyoptions)
* [SnotifyButton](#snotifybutton)
* [SnotifyInfo](#snotifyinfo)
* [Snotify](#snotify)

***

## SnotifyConfig 

> ### timeout?  
**Type:** `Number`  
**Default:** `2000`  
**Description:** Toast timeout in milliseconds. 0 - Disable timeout

> ### showProgressBar?
**Type:** `Boolean`  
**Default:** `true`  
**Description:** Enable/Disable progress bar. Disabled if timeout is 0.

> ### type?
**Type:** [SnotifyType](https://github.com/artemsky/ng-snotify/wiki/Enums#snotifytype)  
**Default:**: Depends on toast type - success | async | error | etc...  
**Description:** Type of toast, affects toast style. It's not recommended to change it.

> ### closeOnClick?
**Type:** `Boolean`  
**Default:** `true`  
**Description:** Enable/Disable toast close by clicking on it

> ### pauseOnHover?
**Type:** `Boolean`  
**Default:** `true`  
**Description:** Enable/Disable pause on mouse enter

> ### buttons?
**Type:** [[SnotifyButton](https://github.com/artemsky/ng-snotify/wiki/Interfaces#snotifybutton), [SnotifyButton](https://github.com/artemsky/ng-snotify/wiki/Interfaces#snotifybutton)] | [[SnotifyButton](https://github.com/artemsky/ng-snotify/wiki/Interfaces#snotifybutton)]  
**Default:**  
```typescript
[ 
  {
    text: 'Ok',
    action: null,
    bold: true
  }, 
  {
    text: 'Cancel',
    action: null,
    bold: false
  } 
]
```  
**Description:** Buttons config for Confirmation & Prompt types


> ### placeholder?
**Type:** `String`  
**Default:** Default: `Enter answer here...`  
**Description:** Placeholder for Prompt toast

> ### titleMaxLength?
**Type:** `Number`  
**Default:** `16`  
**Description:** Toast title maximum length

> ### bodyMaxLength?
**Type:** `Number`  
**Default:** `150`  
**Description:** Toast body maximum length

> ### icon?
**Type:** `string`  
**Default:** null  
**Description:** Custom icon url/path.

> ### backdrop?
**Type:** `number`  
**Default:** -1  
**Description:** Backdrop opacity. Range - `0.0 - 1.0`. Disabled `-1` 

***
## SnotifyOptions

> ### maxOnScreen?
**Type:** `Number`  
**Default:** `8`  
**Description:** Max toast items on screen.  
For example you want to display 3 toasts max at the time. But for some purposes your system calls it 10 times.  
With this option, 3 toast will be shown. And after each of it will disappear, new toast from the queue will be shown.

> ### newOnTop?
**Type:** `Boolean`  
**Default:** `true`  
**Description:** Should new items come from top or bottom side.  
This option created for styling purposes.  
For example, if your toast position is TOP-RIGHT. It's not very nice, when items comes from top and pulls down all other toasts

> ### position?
**Type:** [SnotifyPosition](https://github.com/artemsky/ng-snotify/wiki/Enums#snotifyposition)  
**Default:** `right_bottom`  
**Description:** Toasts position on screen

> ### transition?
**Type:** `Number`  
**Default:** `400`  
**Description:** Transition on toast show/hide animation

> ### maxHeight?
**Type:** `Number`  
**Default:** `300`  
**Description:** Toast maximum height in pixels

***

## SnotifyButton

> ### text
**Type:** `String`  
**Default:** `2000`  
**Description:** Toast timeout in milliseconds. 0 - Disable timeout

> ### action?: (text?: string) => void
**Type:** `Callback`  
**Default:** `null`  
**Description:** Action which will be called after button click.

> ### bold?
**Type:** `Boolean`  
**Default:** Yes - `true` | No - `false`  
**Description:** Make button text bold or not

***

## SnotifyInfo

> ### action
**Type:** [SnotifyAction](https://github.com/artemsky/ng-snotify/wiki/Enums#snotifyaction)  
**Description:** Toast lifecycle action (onInit, onDestroy, etc...)

> ### toast
**Type:** [SnotifyToast](https://github.com/artemsky/ng-snotify/wiki/Interfaces#snotify)  
**Description:** Toast which triggered this action

***

## Snotify

> ### title
**Type:** `String`  
**Description:** Toast Title

> ### body
**Type:** `String`  
**Description:** Toast message

> ### config?
**Type:** [SnotifyConfig](https://github.com/artemsky/ng-snotify/wiki/Interfaces#snotifyconfig)  
**Description:** Toast configuration object


_____
All interfaces can be imported from `ng-snotify` 