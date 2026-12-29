+++
category = "bug-fixes"
area = "gles"
+++

Surfaces configured with `CompositeAlphaMode::Opaque` are now presented as opaque on EGL drivers with `EGL_EXT_present_opaque`. Previously, compositors could blend them with what is behind the window.
