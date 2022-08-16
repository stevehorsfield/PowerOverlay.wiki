On this page:

* Simulating input
* Technology choice
* Implementation goals

## Simulating input

As a developer, my first thought was to just simulate window messages such as WM_KEYUP, WM_CHAR and so on. In practice, that does not work reliably as the Win32 subsystem maintains keyboard and mouse state separately and applications access that state when processing these messages. That means that although it sometimes works for basic cases, as soon as state is accessed it falls down.

The second approach was to use the AttachThreadInput function. Although this is also the current approach, several hurdles were seen along the way. The initial implementation improved on the window message approach by successfully handling more complex key presses and sequences. It was only when support for mouse interactions was added that limitations became apparent.

For example, performing a drag-select wouldn't show the bounding box even when delays were inserted. There were problems with some popup menu items not interacting correctly as well. My next clue was when I saw that input didn't seem to respond immediately when delays were added, but only after all delays were processed, even when input was sent in batches.

This experience led me to reverse the AttachThreadInput process when sleeping after which input behaviour was much more like what a user could expect. I believe that this actually resolved several issues, although it has probably left some extra side effects and may need revisiting.

Another consideration is that mouse movement is normally relative to the cursor position and tracks the majority, if not all, of the pixels crossed by a movement. In the initial implementation I just moved the mouse cursor to the target position in a single step. Before I found the delay issue in AttachThreadInput, I thought some of the issues might be due to not tracking the mouse pointer across individual window boundaries. Therefore, I adapted the mouse input to inject all of the intermediate positions. This is probably unnecessary but it did partially solve some issues when I first did it. I also tried switching to relative movement but this didn't actually solve anything and so I switched that back.

Two final notes. Firstly, AttachThreadInput can be detected as software injected input and so an application can choose to handle this differently or not at all. Secondly, AttachThreadInput dates back to the transition from Win16 to Win32 and is known to create many risks of hung applications and other issues. It seems unlikely that PowerOverlay will cause problems due to the short time that it is attached but it is certainly not a clean solution.

Without dedicated support from Microsoft, either as a hardware driver or as an improved API, all solutions will be a hack of some kind.

## Technology choice

When starting this project, as a hobby, I was looking for something I had prior experience in, or else straightforward to pick up, would support native API access, and could produce a GUI quickly.

My first choice was an Electron JavaScript app, but I wasn't able to create a transparent top-level window. That ruled that out.

I considered Flutter, for example, but didn't have prior experience and couldn't be sure I wouldn't hit a major blocker.

In the end, I selected .NET because I had a lot of prior experience and was sure I could make it work. I chose WPF because I thought XAML would provide better layout options than WinForms. I chose WPF over .NET MAUI/UI3 because it was still in beta and documentation was not great. UI2 doesn't support desktop apps and wouldn't have worked. So although WPF is quickly becoming a legacy platform, it was the choice I felt had the most going for it.

## Implementation goals

My goal was to create a small, working app within a couple of weeks before I hit many new commitments on my time. The number of features quickly grew but my focus hasn't been to make something well structured, maintainable or easy to co-develop with others. It's really been for speed of development and I've adjusted my style as the capabilities and complexities develop in the codebase.

I'll likely refactor things as time progresses, assuming I have opportunity. This doesn't stop the tool from working and the codebase is small enough that someone could grasp it in a few hours.
