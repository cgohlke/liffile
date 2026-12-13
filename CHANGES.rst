..
  This file is updated by setup.py. Do not edit.

Revisions
=========

2026.12.12

- Fix reading RGB images with rows padded by less than one pixel.
- Require unpadded out shape for stride-aligned RGB images (breaking).
- Add offset and rowstride parameters to LifMemoryBlock.read_array.
- Raise LifFileError for invalid XML headers.
- Log error for unsupported LIF versions and corrupted memory block headers.
- Update shared code.
- Improve docstrings.

2026.11.12

- Fix infinite recursion on cyclic references in XLEF, XLCF, and XLLF files.
- Fix images of all but first parent missing in LIFEXT files.
- Fix BGR channel order and names of XLIF images referencing external files.
- Raise LifFileError for dimensions with zero BytesInc.

2026.11.8

- Fix reading stride-aligned RGB images and frames.
- Fix LifFile.xml_header truncated for memory-mapped XML files.
- Fix LifChannel.is_lut_inverted always True.
- Fix images with duplicate paths in child files overwritten.
- Fix parent_image and child_images with regex characters in paths.
- Fix reading frames of images with multiple channel axes.
- Fix child files not closed when opening child fails.
- Fix old-style LOF files with XML special characters in file name.
- Raise LifFileError instead of KeyError or AssertionError for corrupted files.

2026.10.14

- Fix child files not closed when LifFile is opened from binary stream.
- Fix zero-length frame selections squeezed like singleton dimensions.
- Fix missing index validation for frames in XLIF referencing OME/AIVIA TIFF.

2026.10.8

- Support XLLF (folder view) files.

2026.10.3

- Do not remove images with duplicate paths (bioio-lif issue 55).

2026.7.14

- Add option to memory-map LIF files.
- Drop support for numpy 2.0 (SPEC0).
- Support Python 3.15.

2026.4.11

- Add channel name resolution to LifImage via coords['C'] and coords['S'].
- Drop support for Python 3.11.

2026.2.16

- Change timestamps to None if not present (breaking).
- Fix inefficient timestamp parsing.
- Fix inefficient LifFile.close().
- Add tilescan property to LifImage.

2026.2.15

- Add experimental frame-based interface to LifImage.
- Fix code review issues.

2026.1.22

- Fix reading sequence of LifMemoryBlocks.
- Change unknown axis code to '?'.

2026.1.14

- Improve code quality.

2025.12.12

- Remove deprecated LifFile.series and xml_element_smd properties (breaking).
- Improve code quality.

2025.11.8

- Add option to find other LifImageSeries attributes than path.
- Return UniqueID in LifImage.attrs.
- Factor out BinaryFile base class.

2025.9.28

- Derive LifFileError from ValueError.
- Minor fixes.
- Drop support for Python 3.10.

2025.5.10

- Support Python 3.14.

2025.4.12

- Improve case_sensitive_path function.

2025.3.8

- Support LOF files without LMSDataContainerHeader XML element.

2025.3.6

- Support stride-aligned RGB images.

2025.2.20

- Rename LifFileFormat to LifFileType (breaking).
- Rename LifFile.format to LifFile.type (breaking).

2025.2.10

- Support case-sensitive file systems.
- Support OMETiffBlock, AiviaTiffBlock, and other memory blocks.
- Remove LifImageSeries.items and paths methods (breaking).
- Deprecate LifImage.xml_element_smd.
- Fix LifImage.parent_image and child_images properties for XML files.
- Work around reading float16 blocks from uint16 OME-TIFF files.

2025.2.8

- Support LIFEXT files.
- Remove asrgb parameter from LifImage.asarray (breaking).
- Do not apply BGR correction when using memory block frames.
- Avoid copying single frame to output array.
- Add LifImage.parent_image and child_images properties.
- Add LifImageSeries.find method.

2025.2.6

- Support XLEF and XLCF files.
- Rename LifFile.series property to images (breaking).
- Rename imread series argument to image (breaking).
- Remove LifImage.index property (breaking).
- Add parent and children properties to LifFile.
- Improve detection of XML codecs.
- Do not keep XML files open.

2025.2.5

- Support XLIF files.
- Revise LifMemoryBlock (breaking).
- Replace LifImage.is_lof property with format (breaking).
- Require imagecodecs for decoding TIF, JPEG, PNG, and BMP frames.

2025.2.2

- Add LifFlimImage class.
- Derive LifImage and LifFlimImage from LifImageABC.
- Rename LifImage.guid property to uuid (breaking).
- Add LifFile.uuid property.

2025.1.31

- Support LOF files.
- Make LifFile.xml_header a function (breaking).

2025.1.30

- Remove LifFile.flim_rawdata (breaking).
- Add index, guid, and xml_element_smd properties to LifImage.

2025.1.26

- Fix image coordinate values.
- Prompt for file name if main is called without arguments.

2025.1.25

- Initial alpha release.
