## Welcome to the nx-webstorm Alpha Roadmap!

### Features that we would love to complete
- [x] **Settings:** Add settings for the Nx plugin, to allow configuring certain properties for your optimal workflow.
  * Be able to configured which `npm packages` 📦  within node_modules to scan for schematics. This is the most **Recommended** configuration to use for optimization and speed purposes, so that on starting Webstorm ⚡, it doesn't have to scan your whole node_modules (which can get quite large 😅).
  * Be able to set `toggle` 🔛 to scan the whole `node_modules` folder for schematics effectively disabling the above feature 🚫. Not recommended for speed purposes as mentioned above, but is easier to maintain since you don't have to manually add any package to the nx plugin settings whenever you add a new `npm package` 📦 that may have schematics.
- [x] **Icons:** Add Nrwl icon svg to the Nx tab so that it looks sexy 🔥 and consistent with the rest of the tabs within Webstorm ⚡
- [x] **Projects:** Be able to feed the list of available projects inside some dropdown controls for running schematics.
  * Similar to `Nx Console`, it would be nice to be able to have certain fields in schematics to have a dropdown search/filter list of existing projects within a repo.
  * This will make it easier for running schematics against projects without needing to paste the absolute path to the projects barrel file.
- [ ] **Fallback:** Allow plugin to be used outside of Nx projects.
  * Currently the plugin is only enabled if you have a valid `nx.json` within the project. While it would be nice for everyone to use Nx 🐳 🦄 , we can try to support other projects such as plain angular projects, and read the default schematics there. This would require some fallback, since by default we would be running nx commands throughout.
- [ ] **Documentation:** Better documentation on each class, function, and file within the repo to allow better readability and future feature development as we get more contributors.
- [ ] **TBD:** Any additional features are still TBD, and we are open to suggestions. There will be more in the Beta phase 😄 

### Plan for Beta
Main plan for Beta is to start adding the additional commands outside of the common `Generate` command, similar to how the `Nx Console` has it for VsCode.