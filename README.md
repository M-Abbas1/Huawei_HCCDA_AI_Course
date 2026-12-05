# Huawei HCCDA AI Course

Course notes, lecture materials, Python examples, Jupyter notebooks, and practical projects for the Huawei HCCDA AI course. Content is arranged by course week so you can follow the material in sequence or jump to a topic.

## Course outline

| Folder | Topics and materials |
| --- | --- |
| [`week_01`](week_01/) | AI introduction and Python fundamentals |
| [`week_02`](week_02/) | AI overview and Huawei AI solutions |
| [`week_03`](week_03/) | Python modules, file handling, exceptions, OOP, and AI integration requirements |
| [`week_04`](week_04/) | NumPy, pandas, data visualization, and introductory regression |
| [`week_05`](week_05/) | Linear and logistic regression, model inference, and Huawei Cloud ModelArts |
| [`week_06`](week_06/) | Classification projects, including handwritten digit recognition |
| [`week_07`](week_07/) | Neural networks, deep learning, APIs, and AI painting |
| [`week_08`](week_08/) | Stable Diffusion, image generation, and CNN projects |
| [`week_09`](week_09/) | IP-Adapter image generation |
| [`week_10`](week_10/) | ControlNet and image generation practices |
| [`week_11`](week_11/) | Styled logo and poster generation |
| [`week_12`](week_12/) | AI application integration and product testing |

Most weekly folders contain lecture PDFs, notebooks, code, and supporting images or data. Practical projects may include their own README and dependency file; use those project-specific instructions when available.

## Getting started

1. Clone or download this repository.
2. Install Python 3 and Jupyter Notebook or JupyterLab.
3. Open the notebook for the week or project you want to study.
4. Install dependencies for that exercise. If it has a `requirements.txt`, run:

   ```bash
   python -m pip install -r requirements.txt
   ```

There is no single dependency file for the whole course: notebooks cover different libraries and projects. Some exercises also require access to Huawei Cloud/ModelArts, pretrained weights, or a dataset described in the project materials.

## Repository layout

```text
week_01/ ... week_12/   Weekly course materials
week_XX/                Lecture PDFs, notebooks, code, and project resources
```

## Working with notebooks

- Run notebooks from their existing folders so relative paths to images and datasets continue to work.
- Some notebooks download data or pretrained models and may need an internet connection.
- Large datasets and trained model files are included only where needed by a practical. Check each project README for setup and training details.

## License and course materials

Licensing is scoped by material type; there is no single license for the entire repository:

- Original source code authored by M-Abbas1 is licensed under the [MIT License](LICENSES/MIT.txt).
- Original written learning materials and diagrams authored by M-Abbas1 are licensed under [CC BY 4.0](LICENSES/CC-BY-4.0.md).
- Huawei/HCCDA course PDFs and outlines, third-party datasets, and other third-party material are excluded from these licenses and remain subject to their respective terms. This also applies to third-party content embedded in notebooks or images.

See [LICENSES/README.md](LICENSES/README.md) for the scope details. Check the source terms before reusing excluded material.
