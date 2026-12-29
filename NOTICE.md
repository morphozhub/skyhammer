# Third-party notices

Parts of the pipelines, `patch.py` and the SEARCH/REPLACE edit request text in `prompts.py`, in both packages (`miner404` and `miner404b`),
come from projects released under the MIT License below.

The weights in `miner404/weights` were trained from DINOv2 (https://github.com/facebookresearch/dinov2), Copyright (c) Meta Platforms, Inc.
and affiliates, licensed under the Apache License, Version 2.0, and changed by training; a copy of the license is in
`miner404/weights/LICENSE`. In a part of the training they learned to predict the outputs of the vision part of GLM-4.6V-Flash
(https://huggingface.co/zai-org/GLM-4.6V-Flash, MIT License); no weights or code of that model are included.

MIT License

Copyright (c) 2026 The authors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
