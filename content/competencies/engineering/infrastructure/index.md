---
title: "Infrastructure"
weight: 10
draft: false
---

We used numerous development tools, obviously we used github as our main version control site. We used VScode as our ide, claude code, unity, and blender. There were numerous issues we ran into trying to combine all of these different tools. To get into a few, I had some issues with the setting up our prefabs for the ships in unity. The main issue was that claude code could only read the meta files from crashes in unity, and could only really interact with our ide VScode. Therefore, whenever we had problems with our prefabs in unity, oftentimes it was left to me to delve into unity to fix these issues. One way to somewhat circumvent these problems, was to create function outputs in our code, to constantly output positions of things within the prefab to better understand the issue.
