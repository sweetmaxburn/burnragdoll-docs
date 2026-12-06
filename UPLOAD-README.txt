BurnRagdoll bilingual static guide — 0.9.4-54

LOCAL: Open index.html for English or zh.html for Chinese. Both work without a server, Node, Python or network access. The archived Chinese 0.9.4.51 Word handbook is a separate download. The legacy 开始阅读.html entry remains for links inside that Word file.

WEBSITE: Copy all files in this folder into the desired static document directory. index.html is the English homepage; zh.html is the Chinese page. Keep media/, media/en/, examples/, and the Word file at their current relative locations. No build step or backend is required. Relative URLs also support a subdirectory such as /manual/; no hostname is hardcoded. Configure the host to serve HTML, PNG, GIF, JSON and file downloads. A .blend is meant to be downloaded and opened with Blender. Ensure the host permits its file size and the .docx file type.

Language switches preserve the current chapter fragment. On desktop the left chapter navigation is visible immediately; on a narrow phone viewport use Contents. GIFs can be paused and respect reduced-motion preference on first load. Printing hides the navigation and animation controls.

There is no remote font, analytics script, automatic update or external runtime. Optional video references are not required for reading. Do not upload internal authoring scripts or QA files; they are not in this folder.

This public repository contains the documentation snapshot; marketplace package submission is a separate process. Example simulation was verified in Windows x64 Blender 5.3.0; performance and general concave-collision limitations are described in the guide.
