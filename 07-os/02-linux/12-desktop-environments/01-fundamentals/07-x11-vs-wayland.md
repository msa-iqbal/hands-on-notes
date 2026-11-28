# X11 vs Wayland

X11 and Wayland are two display system technologies used by Linux graphical desktop environments. They provide the foundation for displaying windows, handling keyboard and mouse input, rendering graphical applications, and managing communication between applications and the desktop.

Understanding their differences helps when choosing a desktop session, troubleshooting graphical problems, configuring remote desktops, or developing Linux desktop applications.

# 🗁 What Is X11?

**X11 (X Window System)** is a network-transparent windowing system originally developed at MIT in 1984. It is commonly implemented on Linux through the X.Org Server.

X11 provides a protocol that allows graphical applications to communicate with an X server.

The X server is responsible for:

* Managing graphical display output.
* Receiving keyboard and mouse input.
* Managing windows and graphical resources.
* Communicating with client applications.
* Supporting remote graphical applications over a network.

A simplified X11 architecture looks like this:

```text
        Graphical Applications
                 |
                 v
          X11 Client Libraries
                 |
                 v
          X.Org Display Server
                 |
                 v
          Graphics Drivers
                 |
                 v
             Hardware
```

A window manager and desktop environment work alongside the X server to provide window decorations, workspaces, panels, application launchers, and other desktop features.

# 🗁 What Is Wayland?

**Wayland** is a modern display protocol designed to simplify the Linux graphical stack and provide a more direct relationship between applications and the display system.

Unlike traditional X11, Wayland does not require a separate central X server with the same architecture.

A Wayland compositor performs the responsibilities of both a display server and a window manager.

Examples include:

* Mutter in GNOME.
* KWin in KDE Plasma.
* Sway in the wlroots ecosystem.
* Weston, a reference Wayland compositor.

A simplified Wayland architecture looks like this:

```text
        Graphical Applications
                 |
                 v
          Wayland Protocol
                 |
                 v
          Wayland Compositor
                 |
                 v
          Graphics Drivers
                 |
                 v
             Hardware
```

The compositor manages windows, coordinates graphical output, processes input events, and controls how applications interact with the display.

# 🗁 Main Architectural Differences

| Feature | X11 | Wayland |
|---|---|---|
| Architecture | Client-server display system | Compositor-centered protocol |
| Display server | Separate X server | Compositor |
| Window management | Separate window manager | Integrated into compositor |
| Input handling | X server manages input | Compositor manages input |
| Rendering | Multiple rendering paths | Compositor-centered presentation |
| Security isolation | Traditionally less restrictive | Stronger application isolation |
| Remote display | Built-in network transparency | Requires additional protocols or tools |
| Screen capture | Established X11 mechanisms | Permission-controlled capture mechanisms |
| Display scaling | Historically limited fractional scaling | Better support for modern scaling |
| Multi-monitor handling | Supported | Supported with modern compositor capabilities |

# 🗁 How X11 Works

X11 uses a client-server model.

A graphical application acts as an X11 client and sends requests to the X server.

For example, when an application creates a window:

1. The application connects to the X server.
2. It requests the creation of a window.
3. The X server manages the window resource.
4. The window manager controls its placement and decorations.
5. The application draws its graphical content.
6. The X server and graphics stack present the result on the display.

X11 supports network transparency. An application can run on one computer while its graphical interface is displayed on another computer.

For example:

```bash
ssh -X username@192.168.1.100
```

After connecting, launching a supported graphical application can display its window on the local desktop.

X11 forwarding requires SSH server and client support, an X server on the local machine, and appropriate authorization.

# 🗁 How Wayland Works

Wayland uses a compositor-centered architecture.

When an application starts:

1. It connects to the Wayland compositor.
2. It creates a surface for its graphical content.
3. It renders content into buffers.
4. It communicates buffer information to the compositor.
5. The compositor combines application surfaces.
6. The compositor presents the final desktop image.

The compositor also controls input delivery.

Applications generally receive input only when the compositor determines that they should receive it. This provides stronger isolation between applications.

# 🗁 Security Differences

One important reason for developing Wayland was to improve the security model of Linux graphical sessions.

Traditional X11 allows connected clients substantial visibility and control over other clients in the same display session.

Depending on the configuration, an X11 application may be able to:

* Observe keyboard input intended for another application.
* Capture screen contents.
* Inspect information about other windows.
* Send input events to other applications.

Wayland introduces stronger isolation.

Normally, an application cannot freely inspect or control other applications. Screen capture, remote control, and input injection are mediated through compositor-supported mechanisms.

However, Wayland security depends on the compositor, desktop environment, permissions, and supporting services.

# 🗁 Performance and Rendering

Both X11 and Wayland can provide excellent graphical performance.

Wayland is designed to simplify the display pipeline and can reduce unnecessary coordination between components.

Potential benefits include:

* Better integration with modern graphics technologies.
* Improved handling of mixed-DPI displays.
* More consistent frame presentation.
* Reduced tearing in supported configurations.
* Better integration with modern compositors.

Actual performance depends on the graphics driver, compositor, application toolkit, hardware, and desktop configuration.

Wayland is not automatically faster in every workload.

# 🗁 Display Scaling and Multiple Monitors

Modern displays frequently use different resolutions and pixel densities.

For example:

* Laptop display: 1920 × 1080.
* External monitor: 3840 × 2160.
* Laptop scaling: 125%.
* External monitor scaling: 150%.

Wayland compositors generally provide more flexible per-monitor scaling.

X11 historically uses a more global scaling model, which can cause problems when monitors have different pixel densities.

Some X11 desktop environments offer workarounds, but fractional scaling and mixed-DPI behavior can be less consistent.

# 🗁 Application Compatibility

Most modern Linux graphical applications support Wayland directly or through compatibility layers.

Common application toolkits include:

* GTK.
* Qt.
* Electron.
* SDL.
* GLFW.

Some older applications still depend on X11-specific behavior.

Wayland supports many such applications through **XWayland**.

XWayland is an X server that runs as a compatibility layer inside a Wayland session.

Its purpose is to allow traditional X11 applications to run without requiring the entire desktop session to use X11.

A simplified compatibility architecture:

```text
       Native Wayland Apps
                 |
                 v
          Wayland Protocol
                 |
                 v
          Wayland Compositor
                 ^
                 |
              XWayland
                 ^
                 |
          Legacy X11 Apps
```

Check whether an application is using Wayland or XWayland through its application-specific diagnostic tools. The environment variable `WAYLAND_DISPLAY` alone does not prove that every application is running natively on Wayland.

# 🗁 Check the Current Display Session

Use the following command to identify the current session type:

```bash
echo $XDG_SESSION_TYPE
```

Possible output:

```text
wayland
```

Or:

```text
x11
```

You can also inspect the session environment:

```bash
echo $WAYLAND_DISPLAY
echo $DISPLAY
```

Typical interpretations:

| Variable | Meaning |
|---|---|
| `WAYLAND_DISPLAY` | Wayland display socket used by clients |
| `DISPLAY` | X11 display connection, also commonly set in XWayland sessions |
| `XDG_SESSION_TYPE` | Current desktop session type |

For a more complete session overview:

```bash
loginctl
```

Find your session ID and inspect it:

```bash
loginctl show-session SESSION_ID \
  -p Type \
  -p Desktop \
  -p Name
```

Replace `SESSION_ID` with the actual session identifier.

# 🗁 Switching Between X11 and Wayland

Some Linux distributions provide both session types.

On Ubuntu with GDM, the login screen may offer session choices through the session selector.

Typical procedure:

1. Log out of the current desktop session.
2. Select your user account.
3. Open the session selector, commonly represented by a gear icon.
4. Choose an available session, such as Ubuntu or Ubuntu on Xorg.
5. Log in.

The exact options depend on the installed desktop environment, display manager, and Ubuntu release.

Not every distribution or desktop environment provides both sessions.

# 🗁 Troubleshooting Common Problems

**Application does not start under Wayland**

An older application may depend on X11-specific functionality.

Check whether XWayland is installed and available:

```bash
dpkg -l | grep xwayland
```

On Ubuntu-based systems, install it if required:

```bash
sudo apt update
sudo apt install xwayland
```

**Screen sharing does not work**

Wayland screen sharing commonly relies on desktop portal services and PipeWire.

Check the relevant services:

```bash
systemctl --user status pipewire
systemctl --user status xdg-desktop-portal
```

The desktop-specific portal backend may also be required.

**Remote desktop compatibility problems**

Some remote desktop tools depend on X11-specific interfaces. Use a tool that supports the current Wayland compositor and its remote desktop interfaces.

**Graphics or application glitches**

Check:

* Graphics driver compatibility.
* Desktop environment updates.
* Application toolkit versions.
* XWayland availability.
* Compositor-specific bug reports.

If a particular application has a known compatibility problem, testing an X11 session can help determine whether the issue is Wayland-specific.

# 🗁 When to Choose X11

X11 may be appropriate when:

* An essential application depends on X11-specific behavior.
* A legacy remote display workflow requires X11 forwarding.
* A particular graphics or input device works better with the X11 session.
* A required desktop tool does not yet support Wayland.

# 🗁 When to Choose Wayland

Wayland is generally a good choice when:

* Using a modern Linux desktop environment.
* Working with high-resolution or mixed-DPI displays.
* Using modern graphics hardware and drivers.
* Prioritizing stronger application isolation.
* Using modern screen-sharing and desktop integration features.

# 🗁 Practical Commands Reference

| Command | Purpose |
|---|---|
| `echo $XDG_SESSION_TYPE` | Identify session type |
| `echo $DISPLAY` | Inspect X11 display variable |
| `echo $WAYLAND_DISPLAY` | Inspect Wayland display socket |
| `loginctl` | List login sessions |
| `loginctl show-session ID -p Type` | Inspect session type |
| `dpkg -l \| grep xwayland` | Check XWayland package |
| `systemctl --user status pipewire` | Check PipeWire |
| `systemctl --user status xdg-desktop-portal` | Check desktop portal service |

# 🗁 Practical Exercises

**Exercise: Identify your display session**

Run:

```bash
echo $XDG_SESSION_TYPE
```

Record whether your current session uses X11 or Wayland.

**Exercise: Inspect display variables**

Run:

```bash
printf "Session: %s\n" "$XDG_SESSION_TYPE"
printf "X11 Display: %s\n" "$DISPLAY"
printf "Wayland Display: %s\n" "$WAYLAND_DISPLAY"
```

Compare the results and explain why both display variables may exist in a Wayland session.

**Exercise: Inspect your login session**

Run:

```bash
loginctl
```

Find your current session ID, then run:

```bash
loginctl show-session SESSION_ID \
  -p Type \
  -p Desktop \
  -p Name
```

**Exercise: Compare session behavior**

If both session types are available:

1. Log in using Wayland.
2. Test your normal applications.
3. Test screen sharing and remote desktop tools.
4. Log out.
5. Log in using X11.
6. Compare application compatibility and display behavior.

# 🗁 Knowledge Check

1. What is the X Window System?
2. What is the main architectural difference between X11 and Wayland?
3. What is a Wayland compositor?
4. Why does Wayland provide stronger application isolation?
5. What is XWayland?
6. How can you identify your current display session?
7. Why can X11 applications run inside a Wayland session?
8. Which display system generally provides better support for mixed-DPI scaling?

# 🗁 Key Takeaways

* X11 is a traditional network-transparent windowing system.
* Wayland is a modern display protocol built around a compositor.
* X11 separates the display server and window manager.
* Wayland compositors combine display management and window management responsibilities.
* Wayland provides stronger application isolation by default.
* XWayland supports legacy X11 applications inside Wayland sessions.
* Both systems can provide good performance, depending on the hardware and software stack.
* Modern Linux desktop environments increasingly use Wayland as their primary session technology.

# 🗁 Further Reading

* [Wayland Documentation](https://wayland.freedesktop.org/)
* [X.Org Foundation](https://www.x.org/)
* [X.Org Server Documentation](https://www.x.org/wiki/)
* [XWayland Documentation](https://wayland.freedesktop.org/xserver.html)
* [GNOME Documentation](https://help.gnome.org/)
* [KDE Documentation](https://docs.kde.org/)
