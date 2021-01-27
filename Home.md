# Animaide 1.0.1

>#### New in this version:
>
>This project was in hiatus for the entire past complicated year, but I started to work on it again. I mainly 
focused on bug fixes and addressing some design issues. It looks and works a bit different.
>
>Here is the summary of the changes:
>
>- Hopefully a large amount of bugs has been addressed.
>- Aside from the Graph editor, now it's also available in the DopeSheet, Timeline and 3D View editors.\
  The only tool in the graph editor is curveTools. AnimOffset has to live in an animation area.
>- All the tools can now be found on a Menu on each of the editors.
>- You can add your own shortcuts.
>- Sliders are now called **curveTools**. Now use buttons instead of the pseudo sliders it used before 
  (the implementation was confusing).
>- **curveTools** can be used in two modes: compact, and a new expanded mode. The expanded mode substitute 
  the option of adding new "sliders".\
  ![Expanded Mode](https://github.com/aresdevo/animaide/blob/master/images/expanded_mode.gif)
>- Reference Frames can now also be modified by moving the markers (when the "use markers" option is active).
>- You can store reference frames as bookmarks in a new panel list.\
  ![Frame Bookmarks](https://github.com/aresdevo/animaide/blob/master/images/frame_bookmarks.gif)
>- AnimTransform is now called **animOffset**.
>- Mask creation is now interactive.\
  ![Mask Creation](https://github.com/aresdevo/animaide/blob/master/images/mask_creation.gif)
>- The mask creation tool use modifier keys to activate different options.
>- The option in the preferences to modify the interpolation of the mask soft margins (or blends) now work.
>- **animOffset** no longer deactivates **curveTools**. They can coexist now.\
  ![Tools Can Coexist](https://github.com/aresdevo/animaide/blob/master/images/tools_can_coexist.gif)
>- Added a new way of using the **curveTool**. If you don't like how the tools become active as soon as 
  you select them, there is an option in the preferences now to change that. If you unselect the option called:
  "Activate on release" the tools will become active only after you left-click and drag. Let me know if you would
  prefer it unselected by default.\
  ![Installing 2](https://github.com/aresdevo/animaide/blob/master/images/active_on_release.gif)

>### IMPORTANT
>If you are coming from the previous version, you might have some issues with the shortcuts. The reason is that
**AnimAide** had its oun built-in shortcuts, and they might still live in your preferences.
If that is the case you should go to "keymaps" in the preference window and there go to the "animation" sub-panel.\
![Shortcut Troubleshoot](https://github.com/aresdevo/animaide/blob/master/images/shortcut_troubleshoot.gif)
