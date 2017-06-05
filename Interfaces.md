## SnotifyConfig 

> ## timeout  
> **Type:** `Number`  
> **Default:** `2000`  
> **Description:** Toast timeout in milliseconds. 0 - Disable timeout

> ## showProgressBar
> **Type:** `Boolean`  
> **Default:** `true`  
> **Description:** Enable/Disable progress bar. Disabled if timeout is 0.

> ## type
> **Type:** `SnotifyType`  
> **Default:**: Depends on toast type - success | async | error | etc...  
> **Description:** Type of toast, affects toast style. It's not recommended to change it.

> ## closeOnClick
> **Type:** `Boolean`  
> **Default:** `true`  
> **Description:** Enable/Disable toast close by clicking on it

> ## pauseOnHover
> **Type:** `Boolean`  
> **Default:** `true`  
> **Description:** Enable/Disable pause on mouse enter

> ## buttons
> **Type:** `[SnotifyButton, SnotifyButton] | [SnotifyButton]`  
> **Default:** `[ {text: 'Ok', action: null, bold: true}, {text: 'Cancel', action: null, bold: false} ]`  
> **Description:** Buttons config for Confirmation & Prompt types


> ## placeholder
> **Type:** `String`  
> **Default:** Default: `Enter answer here...`  
> **Description:** Placeholder for Prompt toast

> ## titleMaxLength
> **Type:** `Number`  
> **Default:** `16`  
> **Description:** Toast title maximum length

> ## bodyMaxLength
> **Type:** `Number`  
> **Default:** `150`  
> **Description:** Toast body maximum length

***
