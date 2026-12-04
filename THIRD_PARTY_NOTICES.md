# Source license and dependency notes

The Python source, project configuration and translation resources in this package derive from the BurnRagdoll 0.9.4.51 project release, with XPBD edition changes. They are distributed under GPL-3.0-or-later. The complete GNU GPL v3 license is included in LICENSE.txt. The GNU license text is an FSF publication; this notice does not claim its authorship.

Blender, its Python runtime and public APIs (including bpy, bmesh, mathutils, gpu, blf and bpy_extras) must be installed separately and are not redistributed here. The package imports only Python standard-library modules and Blender public modules. It contains no vendored third-party Python library, compiled add-on extension, executable or external solver worker. Geometry is procedurally constructed through Blender Mesh APIs; no third-party character models, textures or rigs are included.

Declared project authorship and a GPL notice do not, by themselves, establish the full historical provenance of each contribution. No complete contributor/upstream permissions register was present in the source release. Before public distribution, the publisher must confirm rights to the project contributions and configuration resources, and preserve the copyright notices and compatible licenses for any upstream code found later. The independent source audit must not be described as legal clearance or marketplace approval.

## Historical research references

Development records show review of the public Ragdoll Blender bridge and Ten Minute Physics educational material. This is distinct from including their libraries or proprietary engines. A comparison against the sampled upstream files found no run of three consecutive nontrivial whitespace-normalized source lines shared with the 45 Python files in this package; this limited check does not establish independent authorship or rule out adapted code. The original permissive notices below are retained conservatively because a complete line-by-line historical reference register was not kept.

### Ragdoll Blender bridge — MIT notice

Source: https://github.com/ragdolldynamics/ragdoll-blender/blob/main/LICENCE
This applies to the public Python bridge reference, not any proprietary Ragdoll Core.

Copyright © 2024 Imbalance Ltd.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### Ten Minute Physics — MIT notice

Source: https://github.com/matthias-research/pages/blob/master/tenMinutePhysics/22-rigidBodies.html

Copyright 2024 Matthias Müller - Ten Minute Physics, 
www.youtube.com/c/TenMinutePhysics
www.matthiasMueller.info/tenMinutePhysics

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### Other reference checks

The Physics Puppet reference identifies Copyright (C) 2025 Pierre and GPL v3 or later in its source header. Only its public reference was inspected; its source is not bundled and no matching run was found in the sampled comparison. Blender internal C/math kernels, compiled backends and worker components from the full edition are not included in this edition. The APIs supplied by Blender remain covered by Blender's own distribution.
