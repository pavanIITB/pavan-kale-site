---
title: "Doctor Pi"
description: "A first-year plant inspection robot and a lesson in starting smaller."
date: 2026-11-27
topic: projects
cover:
  image: "/assets/stories/doctor-pi-arm.webp"
  alt: "A jointed robot arm reaching over a potted plant on the workbench"
  caption: "Doctor Pi with a plant on the bench"
  width: 1385
  height: 1846
thumbnail:
  image: /assets/stories/thumbs/doctor-pi-arm.webp
  width: 240
  height: 320
---

The plant on the bench was a patient test subject. A few of us at IIT Bombay had fitted a camera to a five-axis arm on a wheeled base. We wanted to point it at a leaf and pick out a visible yellow spot. Calling it Doctor Pi was more ambitious than anything we could actually diagnose.

<figure class="journey-photo">
  <img src="../../assets/stories/doctor-pi-camera.webp" width="606" height="606" loading="lazy" alt="Camera test showing coloured rectangles around two faces and their eyes">
  <figcaption>Testing face and eye detection during the Doctor Pi project</figcaption>
</figure>

Here’s a detour from the same project folder. The camera has drawn boxes around our faces and eyes. I like that picture because you can see straight away what the camera picked up. With a leaf, even agreeing on what counted as a spot took more care.

Moving one joint changed the camera angle. Moving the plant changed the light. Once we’d put the whole robot together, several things could explain the same change in the image. If I were doing it again, I’d spend longer with a fixed camera and one leaf before I let the arm move. It took building the complicated version for me to appreciate the simple test.

## Where the parts meet

Our student robots taught me to pay attention to the places where one person’s work meets another’s. With [Doctor Pi](../doctor-pi-student-robot/), a small change in the arm could change the whole image the software had to read.

When several things have to work together, I like to try a rough version of the whole system early. The parts can still be unfinished. I want enough of each in place to see what one asks of the next.
