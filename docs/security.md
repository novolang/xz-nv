# Security

xz-nv decodes `.xz` and `.lzma` files that other people write.  This
page lists where that data enters the package, the limits the package
holds it to, what a caller gets at each limit, what a decode costs, and
the assessment the package has had.

## Untrusted input

| Entry | Sender | Limits | At the limit | Reach |
| --- | --- | --- | --- | --- |
| `xzdec.feed`, `finish`, `decompress`, `decompress_with`, `decompress_bounded`, `read_all`, `read_all_with`, with a decoder from `decoder` or `decoder_with`: an `.xz` file of one or more streams | The author of the file: a download, an archive member, an upload, a file the user opens | The content of the whole decode: `max_output_bytes`, default 1 GiB.  A block header that declares a size is checked against the room the limit leaves before the block is read; every LZMA2 chunk's declared size is checked before memory is set aside for it.  The dictionary a block asks for: `max_dict_bytes`, default 64 MiB.  The streams in one file: `max_streams`, off by default.  A block header: at most 1024 bytes, from its first byte.  An LZMA2 chunk: at most 65,536 bytes in and 2 MiB out, from its header.  The index: its record count is at most half the bytes that remain. | `XzLimitReached` for the content and the dictionary, `XzTooLarge("max_streams", n)` for the streams.  The decoder stops at its first error, keeps it, and answers it from `error` and `finish`. | None.  The package is `core`: no effects, no FFI, no raw pointers.  `read_all` is charged what the caller's stream costs. |
| `xzdec.decompress_block`, `decompress_block_with`: one block at an offset | As above | The same block limits, with the content of the one block held to `max_output_bytes`. | As above | None |
| `xzdec.index_of`, `xzindex.read`: the index at the end of a stream | As above | The backward size is checked against the bytes before the footer; the record count against the bytes that remain; every record is read with bounds checks; nothing is decompressed. | `XzBadBackwardSize`, `XzIndexMismatch`, `XzTruncated` | None |
| `xzlzma.decompress_alone_with`, `decompress_alone`: a legacy `.lzma` file | As above | `max_output_bytes` against a declared size before decoding and against the content after every symbol; `max_dict_bytes` against the header's dictionary.  `decompress_alone(data, limit)` takes the content limit as a number and no dictionary limit. | `XzLimitReached` | None |
| `xzlzma2.decoder`, `decode_chunk`: LZMA2 chunks into buffers the caller sized | The author of the file | Every chunk's sizes are checked against the bytes that remain and against the caller's buffer; every match distance against the bytes produced. | `XzBufferTooSmall`, `XzTruncated`, `XzDistanceTooFar` | None |

Every length, count, distance and offset the decoder takes from a file
is checked against a limit, against the bytes that remain or against
the bytes produced before it is used to index, to loop, to allocate or
to skip.  A file cut at any byte is an error value, never a shorter
decode.

### What a decode costs

| Part | Memory | Time |
| --- | --- | --- |
| A block | A content buffer that starts at 4 KiB and doubles as the chunks ask, so at most twice the block's content and never more than the room the output limit leaves plus 273 bytes.  It does not depend on the dictionary size the block names. | One pass over the block's input; every chunk is decoded once. |
| The decoder | One probability array of 52,844 bytes, shared by every block; the unused input, which is at most one LZMA2 chunk, one block header or one index; two integers per block of the stream in progress, for the index check. | Each `feed` copies the unused input and the new piece once, so a caller that feeds pieces smaller than a chunk pays for copying the partial chunk once per piece. |
| `decompress`, `read_all` | The input, the content, and the buffer of the largest block: at the default limit about twice the content plus the input.  1 GiB of content from 156 KB of `.xz` peaks at 2.1 GB resident. | Linear in the input plus the content. |
| `decompress_alone` | The input and a content buffer that doubles up to the limit plus 273 bytes. | Linear in the input plus the content. |

A caller that cannot hold the content drives `feed` itself and writes
each piece away as it arrives; the decoder then holds one block's
content at a time.

## Assessment

| | |
| --- | --- |
| Date | 2026-12-05 |
| Commit read | `dc0765b` (0.1.2) |
| Fixed in | 0.2.0 |

What was read: every function of `xzdec`, `xzstream`, `xzblock`,
`xzindex`, `xzfilter`, `xzlzma2`, `xzlzma`, `xzrange`, `xzvli` and
`xzcheck` on the decoding side, for a number from the file used before
it is checked, size arithmetic that can overflow, an allocation sized by
the file's claim, a loop bounded by the file, a panic reachable from
file data, and work that grows faster than the input and the content.

What was tried: files that declare a content size from one byte past the
limit to 4 TiB in a header of a few dozen bytes; files that declare no
size and expand past the limit (156 KB to 1 GiB and 1 GiB plus one byte,
1.2 MB to 8 GiB) under a 3 GB address-space limit, one-shot and fed in
64 KiB pieces; every limit at its value, one past it, raised and turned
off; three dictionary resets inside one block; 20,000 one-byte blocks;
a legacy `.lzma` with and without a declared size at and past the
limit; every truncation of a two-stream file, one-shot and fed a byte
at a time; and 3000 files from a seeded mutation loop (changed bytes,
flipped bits, removed and inserted runs) over a three-block file with
the delta filter and a file of stored chunks, each decoded one-shot, fed
in pieces of random size and as a single block, with the content
checked against the limit.  The cases are in
`tests/xz_limits_tests.nv` and `tests/xz_hostile_tests.nv`.

What was corrected in 0.2.0:

- Every decoding entry point holds the content to a limit, 1 GiB by
  default, checked against a declared block size before the block is
  read and against each chunk's declared size before memory is set aside
  for it.  `XzLimits` names it with the dictionary and stream limits,
  and a `_with` form of each entry point takes one.
- A block's content buffer grows with its chunks from 4 KiB, so a block
  costs memory and time in proportion to its content, not to the
  dictionary size it names.  A chunk is decoded once, and `feed` keeps
  no input of a chunk it has decoded.
- The decoder reads its input through a cursor, keeps the index size as
  a running sum and appends each index record in place, and joins its
  output once, so a file of many blocks takes time in proportion to its
  length.
- A dictionary reset inside a block keeps the content before it, and
  that content counts against the limit.
- `decompress_alone` refuses a file when its content passes the limit,
  not when its buffer would.

Nothing found is open.
