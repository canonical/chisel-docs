---
myst:
  html_meta:
    description: "Explanation of how Chisel works: reading chisel-releases, fetching packages from Ubuntu archives, and extracting selected files into a root file system."
---

(chisel_mo_explanation)=

# How Chisel works

The purpose of Chisel is to create a minimal Ubuntu root file system comprising
only the application and its runtime dependencies. Chisel is especially useful
for developers who are looking to create minimal and distroless-like container
images.

Chisel uses the {{cut_cmd}} to _slice_ Ubuntu packages, as depicted in the workflow below:

<table style="width: 100%;">
  <colgroup>
    <col style="width: 45%;">
    <col style="width: 55%;">
  </colgroup>

<!-- MO 1 -->
  <tr>
    <td>
      <div class="arrow-box">1. Read and parse chisel-releases</div>
    </td>
    <td>

Chisel fetches, reads and validates the {ref}`chisel-release<chisel-releases_ref>`.
This includes parsing the {ref}`chisel_yaml_ref` and {ref}`package slices
files<package_slices_file_ref>` while validating the release and checking for conflicting paths across packages.

</td>
  </tr>


<!-- MO 2 -->
  <tr>
    <td>
      <div class="arrow-box">2. Talk to archives and fetch packages</div>
    </td>
    <td>

Chisel talks to the {ref}`chisel_yaml_format_spec_archives` directly.
It fetches, validates and parses their `InRelease` files.
It then resolves which archive holds the **requested** packages and fetches
the corresponding package tarballs.

</td>
  </tr>

<!-- MO 3 -->
  <tr>
    <td>
      <div class="arrow-box">3. Install package slices</div>
    </td>
    <td>

Chisel groups and merges all slices per package. Then,
for every package, it extracts the **specified slices' paths** into
the provided root file system.
When multiple slices requested share a dependency, Chisel resolves the
shared dependency and extracts each underlying file once.
Files ownership (UID:GID) is not
preserved during this process. The owner of the extracted files
is the current user.

</td>
  </tr>

<!-- MO 4 -->
  <tr>
    <td>
      <div class="arrow-box">4. Run mutation scripts</div>
    </td>
    <td>

Chisel then runs the {{mutation_scripts}}. Only the
{ref}`mutable<package_slices_file_format_slices_contents_mutable>` files may be
modified at this stage. Finally, the files specified with
{ref}`until:mutate<package_slices_file_format_slices_contents_until>` are
removed from the provided root file system.


</td>
  </tr>
</table>
