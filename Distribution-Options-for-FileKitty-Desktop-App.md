<html><head></head><body><h1>Memo: Distribution Options for FileKitty Desktop App</h1>
<h2>Purpose</h2>
<p>Explore and compare two forward-looking options for distributing FileKitty as a user-friendly, trustworthy, and native-feeling desktop application on macOS, with optional cross-platform support. Focus on achieving drag-and-drop installation with proper signing/notarization for trust, and delivering a polished, native GUI experience.</p>
<hr>
<h2>Option 1: SwiftUI Rewrite (macOS Native)</h2>
<h3>Overview</h3>
<p>Rebuild the FileKitty frontend in <strong>SwiftUI</strong> using Xcode. Maintain core backend logic in Python (invoked via <code inline="">Process</code>, <code inline="">PyBridge</code>, or REST API), or port core functionality to Swift if needed.</p>
<h3>Benefits</h3>
<ul>
<li>
<p>First-class native macOS UX (menus, keyboard shortcuts, animations)</p>
</li>
<li>
<p>App Store and notarization support "out of the box"</p>
</li>
<li>
<p>Small binary size and high trust factor</p>
</li>
<li>
<p>Seamless support for dark mode, accessibility, sandboxing</p>
</li>
</ul>
<h3>MVP Goals</h3>
<ul>
<li>
<p>SwiftUI window with basic app layout (sidebar, content pane)</p>
</li>
<li>
<p>Drag-and-drop file support</p>
</li>
<li>
<p>Display preview of selected file metadata</p>
</li>
<li>
<p>Launchable <code inline="">.app</code> bundle with code signing + notarization</p>
</li>
</ul>
<h3>Key Steps</h3>
<ol>
<li>
<p><strong>Xcode Project Setup</strong></p>
<ul>
<li>
<p>Create a new SwiftUI macOS app with proper App Sandbox settings</p>
</li>
</ul>
</li>
<li>
<p><strong>UI Implementation</strong></p>
<ul>
<li>
<p>Build sidebar + detail panel</p>
</li>
<li>
<p>Add file picker and drag/drop support</p>
</li>
</ul>
</li>
<li>
<p><strong>Python Integration</strong></p>
<ul>
<li>
<p>Option 1: Use <code inline="">Process</code> to shell out to Python script</p>
</li>
<li>
<p>Option 2: Package logic into Swift (e.g. JSON parsing)</p>
</li>
</ul>
</li>
<li>
<p><strong>Distribution Prep</strong></p>
<ul>
<li>
<p>Sign with Developer ID cert</p>
</li>
<li>
<p>Notarize with <code inline="">notarytool</code></p>
</li>
<li>
<p>Create <code inline="">.dmg</code> or <code inline="">.zip</code> for drag-install experience</p>
</li>
</ul>
</li>
</ol>
<h3>Lift Involved</h3>
<ul>
<li>
<p>Learning SwiftUI if not already fluent</p>
</li>
<li>
<p>UI rewrite from PyQt to SwiftUI paradigms</p>
</li>
<li>
<p>Build + notarization pipeline using Xcode CLI</p>
</li>
</ul>
<h3>Distribution Outcome</h3>
<ul>
<li>
<p>Fully trusted <code inline="">.app</code> without warnings</p>
</li>
<li>
<p>Ideal for GitHub Releases or Mac App Store (if sandboxing compatible)</p>
</li>
</ul>
<hr>
<h2>Option 2: Tauri + Python (Cross-Platform Hybrid)</h2>
<h3>Overview</h3>
<p>Use <strong>Tauri</strong> to build a lightweight native shell with HTML/CSS/JS frontend and Python backend via IPC or HTTP. Enables cross-platform desktop app with low overhead.</p>
<h3>Benefits</h3>
<ul>
<li>
<p>Cross-platform: build for macOS <strong>and</strong> Windows/Linux</p>
</li>
<li>
<p>Tiny binary size (~5–15 MB)</p>
</li>
<li>
<p>Easy to style and iterate using web technologies</p>
</li>
<li>
<p>Good security defaults and signing support</p>
</li>
</ul>
<h3>MVP Goals</h3>
<ul>
<li>
<p>Tauri app with local file browser and metadata preview pane</p>
</li>
<li>
<p>IPC to call backend Python function for metadata extraction</p>
</li>
<li>
<p>Build signed <code inline="">.app</code> and Windows <code inline="">.exe</code></p>
</li>
</ul>
<h3>Key Steps</h3>
<ol>
<li>
<p><strong>Tauri Project Setup</strong></p>
<ul>
<li>
<p>Use <code inline="">create-tauri-app</code> with Vue, Svelte, or React</p>
</li>
<li>
<p>Enable Python backend via command bridge or local server</p>
</li>
</ul>
</li>
<li>
<p><strong>UI Implementation</strong></p>
<ul>
<li>
<p>File selector UI (with drag/drop or picker)</p>
</li>
<li>
<p>Display metadata returned from backend</p>
</li>
</ul>
</li>
<li>
<p><strong>Build &amp; Sign</strong></p>
<ul>
<li>
<p>macOS: Sign and notarize <code inline="">.app</code> via Tauri’s native tooling</p>
</li>
<li>
<p>Windows: Sign <code inline="">.exe</code> using Tauri and code-signing cert</p>
</li>
</ul>
</li>
<li>
<p><strong>Cross-Platform Testing</strong></p>
<ul>
<li>
<p>Verify <code inline="">.app</code> on macOS (no Gatekeeper issues)</p>
</li>
<li>
<p>Build <code inline="">.exe</code> and run on Windows VM or native system</p>
</li>
</ul>
</li>
</ol>
<h3>Lift Involved</h3>
<ul>
<li>
<p>Learning Tauri’s project setup and IPC model</p>
</li>
<li>
<p>Building frontend UI in chosen JS framework</p>
</li>
<li>
<p>Configuring secure and compatible Python backend bridge</p>
</li>
<li>
<p>Managing platform-specific signing + CI pipeline</p>
</li>
</ul>
<h3>Distribution Outcome</h3>
<ul>
<li>
<p>Trusted <code inline="">.app</code> and <code inline="">.exe</code> with native installer support</p>
</li>
<li>
<p>GitHub Release or auto-update system via Tauri</p>
</li>
</ul>
<hr>
<h2>Summary Comparison</h2>

Feature | SwiftUI | Tauri
-- | -- | --
Native macOS Feel | Excellent | Good (with effort)
Cross-Platform | macOS only | macOS + Windows + Linux
App Size | Small | Very small (~5–15 MB)
Code Signing & Notarization | Native Xcode support | Supported via CLI
UI Framework | SwiftUI | Web-based (Vue/Svelte/React)
Python Integration | Moderate (shell or bridging) | Easy via IPC or HTTP bridge
Learning Curve | Swift, Xcode | Rust basics + JS framework
Drag-and-Drop UX | Yes | Yes
App Store Support | Yes | No (not allowed by Apple)


<hr>
<h2>Recommendation</h2>
<p>Begin with a <strong>SwiftUI MVP</strong> if macOS-native feel and trust are top priorities. Use <strong>Tauri</strong> for broader distribution or faster iteration with modern web tooling. Reevaluate after MVPs based on dev velocity, user feedback, and install friction.</p>
<p>Let me know if you'd like starter projects scaffolded for either.</p></body></html>