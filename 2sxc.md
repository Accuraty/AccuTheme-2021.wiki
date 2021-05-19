## Quick reminders regarding Dnn+2sxc projects

- The "Accu" folder in the 2sxc/Content directory is a [separate GitHub shared project](https://github.com/Accuraty/Accu-Content-app). So you should NOT be creating, editing, or moving anything to that folder as it will get overwritten or deleted when **Accu** gets updated. 

- In 2sxc/Content we don't edit the original files of the [2sxc Content App](https://github.com/2sic/2sxc-content-app). When we make a new View that is custom to the client, we create that in `2sxc/Content/[ABBV]/`.

- In 2sxc/{[any 2sxc app](https://2sxc.org/en/apps)}, we don't modify the original files. And we do not use the client ABBV folder. Instead we copy/paste any file we need to customize in-place, and rename following the BEM pattern, usually leading with the client ABBV, e.g. `..2sxc/Swiper/_MARS__Swiper--basic.cshtml` (original was just `..2sxc/Swiper/_Swiper.cshtml`).

