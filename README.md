# ShineStacker.Sharp

Replaceable C# library for extended depth of field. It aligns frames with a rigid transform and fuses them with a Laplacian pyramid and halo reduction. It does not use Python.

Version 0.1.0, 2026-12-16.

## License

LGPL-3.0-or-later. The full text is in `LICENSE` and `COPYING.LGPL-3.0.txt`. Attribution is in `NOTICE.txt`.

Copyright (C) 2026 Ivan Prikhodko contributors.

The same copyright and `LGPL-3.0-or-later` are written into the assembly metadata when the library is built. The build also copies `LICENSE`, `COPYING.LGPL-3.0.txt`, and `NOTICE.txt` next to the output. This repository does not contain a prebuilt DLL.

This is a derivative work of [Shine Stacker](https://github.com/lucalista/shinestacker) by Luca Lista and contributors. The halo-reduction method was contributed to Shine Stacker by Christopher Wolf.

The Shine Stacker logo is not included and is not licensed with this source.

An application may reference this library. This repository does not list or link to downstream applications.

## What this library does

- Rigid alignment: ORB with Hamming matching, then SIFT with a Lowe ratio of 0.75 if ORB does not produce a valid transform.
- `estimateAffinePartial2D` with RANSAC, followed by a cubic warp and replicate-blur fill outside the frame.
- The reference is the middle frame. Other frames are chained outward from the last successfully aligned neighbor.
- Laplacian pyramid fusion. Coarser levels are chosen from a halo-support map. Pixels are not blended, and no extra contrast is added.
- Input formats: `Bgr24`, `Bgr32`, and `Gray8`. The result is tightly packed `Bgr24`.

This is not a complete port of Shine Stacker. Disk-tiled pyramids, phase correlation, and the Shine Stacker job system are not included.

## Build

The repository contains source only. Do not add a prebuilt DLL. Each user builds the project in their own environment, with their own SDK and packages.

The .NET 10 SDK is required:

```bash
dotnet build ShineStacker.Sharp.sln -c Release
```

The project references the managed package `OpenCvSharp4` 4.14.0.20261127. NuGet restores it during the build. The native OpenCvSharp runtime is not part of this repository. The application that builds or references this library supplies the runtime for its own platform. OpenCvSharp and OpenCV are used unmodified and remain under Apache-2.0.

## Use

```csharp
var frames = new ShineFrame[]
{
    new(width, height, stride, ShinePixelFormat.Bgr24, pixels),
};

ShineStackerResult result = await ShineStackerEngine.StackAsync(frames, progress, cancellationToken);
```

`result.Pixels` is `Bgr24` with stride `width * 3`. `FrameCount` is the number of input frames. `FramesUsed` is the number that remained after alignment. Frames that cannot be aligned are skipped, not blended.

## Publish

The contents of this folder are the root of the public repository. Publish the source, the license, and the notice. Do not add `bin`, `obj`, or built DLLs. Do not add the Shine Stacker logo.
