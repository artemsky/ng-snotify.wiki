# SnotifyService
* [Methods](#methods)
* [Callbacks](#methods)
* [Examples](#examples)
* * [Toasts](#toasts-1)
* * [Callbacks](#callbacks-1)
* * [Custom icon](#custom-icon)
## Methods

### Toasts
* `simple(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *simple*
* `success(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *success*
* `info(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *info*
* `warning(title: string, body: string, config?: SnotifyConfig): number`
> Toast notification of style - *warning*
* `error(title: string, body: string, config?: SnotifyConfig): number)`
> Toast notification of with style - *error*
* `async(title: string, body: string, action: Promise<SnotifyConfig> | Observable<SnotifyConfig>): number`
> Toast notification of style - *info* and loading spinner. It changes style depending on success or error `promise|observable`.  
> You can change displayed data during the loading process using Observable.next()
* `confirm(title: string, body: string, config: SnotifyConfig): number`
> Toast notification of style - *confirm* with two buttons(configurable)
* `prompt(title: string, body: string, config: SnotifyConfig): number`
> Toast notification of style - *confirm* with two buttons(configurable) and input field

### Other
* `setConfig(config: SnotifyConfig, options?: SnotifyOptions): void`
> Set global configuration object
* `get(id: number): SnotifyToast`
> Returns `SnotifyToast` object by id
* `remove(id?: number, remove?: boolean): void`
> If `id` passed, emits toast remove animation, if `id` & `remove` passed, removes toast from notifications array instantly
* `clear(): void`
> Clear notifications array
## Callbacks

* `onHoverEnter(toast: SnotifyToast)`
> Emits on `mouseenter`
* `onHoverLeave(toast: SnotifyToast)`
> Emits on `mouseleave`
* `onClick(toast: SnotifyToast)`
> Emits on `click`
* `beforeDestroy(toast: SnotifyToast)`
> Emits before toast starts to hide
* `afterDestroy(toast: SnotifyToast)`
> Emits after toast has been hidden

## Examples
### Toasts
#### Simple, Success, Info, Warning, Error
```
this.snotifyService.success('Example title!', 'Example body content', {
      timeout: 2000,
      showProgressBar: false,
      closeOnClick: false,
      pauseOnHover: true
    });
```
#### Async

###### Observable
You should pass Promise or Observable of type SnotifyConfig to change some data or do some other actions  
More information how to work with observables:  
https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/create.md
```
this.snotifyService.async('Example title', 'Example body content',
      Observable.create(observer => {
          setTimeout(() => {
            observer.next({
              body: 'Still loading.....',
            });
            }, 1000);

        // Change toast data
        setTimeout(() => {
          observer.next({
            title: 'Success',
            body: 'Example. Data loaded!',
            config: {
              closeOnClick: true,
              timeout: 5000,
              showProgressBar: true
            }
          });

          // Complete observer
          observer.complete();
        }, 5000);

          /* Or call error */
          // setTimeout(() => {
          //   observer.error({
          //     title: 'Error',
          //     body: 'Example. Error 404. Service not found',
          //   });
          // }, 6000);

        }
      )
    );
```
###### Promise

```
this.snotifyService.async('Example title', 'Example body content',
      new Promise((resolve, reject) => {
        setTimeout(() => reject(), 1000);
        setTimeout(() => resolve(), 1500);
      })  
    );
```

#### Prompt
```
const id = this.snotifyService.prompt('Example title', 'Example body content', {
      buttons: [
        {text: 'Yes', action: (text) => console.log('Pressed `Yes` button and text entered: ' + text), bold: false},
        {text: 'No', action: () => this.snotifyService.remove(id), bold: true },
      ],
      placeholder: 'This is the example placeholder which you can pass'
    });
```

#### Confirm
```
this.snotifyService.confirm('Example title', 'Example body content', {
      timeout: 5000,
      showProgressBar: true,
      closeOnClick: false,
      pauseOnHover: true,
      buttons: [
        {text: 'Yes', action: () => console.log('Clicked: Yes'), bold: false},
        {text: 'No', action: () => console.log('Clicked: No'), bold: true},
      ]
    });
```

### Callbacks

```
 this.snotifyService.onHoverEnter = (toast: SnotifyToast) => {
    console.log('Hover enter', toast);
 };

 this.snotifyService.onHoverLeave = (toast: SnotifyToast) => {
    console.log('Hover leave', toast);
 };
```

### Custom icon
Icon viewport is set to 48x48 pixels.
```
this.snotifyService.simple('Example title!', 'Example body content', {
      timeout: 2000,
      showProgressBar: false,
      closeOnClick: true,
      icon: 'assets/custom-svg.svg'
    });
```

Of course you can pass an url, for example `http://placeholde.it/48x100` (this resource will generate us an image with 48x100 dimension).  
And apply `object-fit` to `.snotify-icon` class in your styles

`styles.css`
```
.snotify-icon {
  object-fit: cover;
  width: 100%;
  height: 100%;
  object-position: center;
}
```