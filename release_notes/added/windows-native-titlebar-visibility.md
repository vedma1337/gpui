gpui_platform_windows: `Window::set_native_titlebar_visibility` hides and shows the titlebar of an open window on Windows
too, so an app can switch between the native titlebar and its own without opening the window again. Until now only macOS
supported it.
