# carp-torus-grid

Toroidal `32³ ↔ 160³` (`5×5×5` chunk clipmap) streaming, RLE persistence archive, and GPU `f16` staging shaders for Carp + WebGPU:

- **`chunk_archive.carp` (`ChunkArchive`)**: Sign-split `sdf_u8` lossless-boundary RLE chunk compressor + open-addressed `2048`-slot hash table with Knuth Algorithm R tombstone-free deletion and `1,536`-chunk LRU cap.
- **`pack_and_copy.carp` (`pack-chunk-wgsl`, `copy-wgsl`)**: Batched `f32 -> rgba16float` half-float packer, Frame-0 slab clear, and surgical solid-patch upload compute shaders.
- **`sync_chunk.carp` (`ShadersSyncChunk.sync-chunk-wgsl`)**: Toroidal `160³ -> 32³` GPU-to-CPU chunk readback sync kernel.

## Usage

```clojure
(load "../carp-torus-grid/chunk_archive.carp")
(load "../carp-torus-grid/pack_and_copy.carp")
(load "../carp-torus-grid/sync_chunk.carp")
```
