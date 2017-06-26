# SnotifyService
* [Methods](#methods)
* [Callbacks](#methods)
## Methods

### Toasts
`simple(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *simple*

`success(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *success*

`info(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *info*

`warning(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *warning*

`error(title: string, body: string, config?: SnotifyConfig): number)`
> Toast notification of with style - *error*

`async(title: string, body: string, action: Promise<SnotifyConfig> | Observable<SnotifyConfig>): number`
> Toast notification of style - *info* and loading spinner. It changes style depending on success or error `promise|observable`.  
> You can change displayed data during the loading process using Observable.next()

`confirm(title: string, body: string, config: SnotifyConfig): number`
> Toast notification of style - *confirm* with two buttons(configurable)

`prompt(title: string, body: string, config: SnotifyConfig): number`
> Toast notification of style - *confirm* with two buttons(configurable) and input field

### Other

`setConfig(config: SnotifyConfig, options?: SnotifyOptions): void`
> Set global configuration object

`get(id: number): SnotifyToast`
> Returns `SnotifyToast` object by id

`remove(id?: number, remove?: boolean): void`
> If `id` passed, emits toast remove animation, if `id` & `remove` passed, removes toast from notifications array instantly. If no param passed it is the same as `clear()`

`clear(): void`
> Clear notifications array

## Callbacks

`onInit(toast: SnotifyToast)`
> Emits on toast has been initialized

`onHoverEnter(toast: SnotifyToast)`
> Emits on `mouseenter`

`onHoverLeave(toast: SnotifyToast)`
> Emits on `mouseleave`

`onClick(toast: SnotifyToast)`
> Emits on `click`

`beforeDestroy(toast: SnotifyToast)`
> Emits before toast starts to hide

`afterDestroy(toast: SnotifyToast)`
> Emits after toast has been hidden