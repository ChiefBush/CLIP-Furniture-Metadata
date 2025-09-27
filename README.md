# CLIP-Furniture-Metadata

An AI-powered furniture recommendation system that analyzes room images and suggests suitable IKEA furniture based on available space and style.

## Features

1. Space Analysis
   - Detects available spaces in room photos
   - Measures dimensions and area
   - Considers aspect ratios and room layout

2. Style Analysis
   - Color palette detection
   - Texture analysis
   - Room style classification

3. Smart Recommendations
   - Size-appropriate furniture suggestions
   - Style-matched pieces
   - Multi-category recommendations

## Requirements

- Python 3.x
- PyTorch
- OpenCV
- NumPy
- Pillow
- scikit-learn
- matplotlib

## Installation

```bash
pip install opencv-python torch torchvision numpy Pillow requests matplotlib scikit-learn
```

## Usage

1. Load and analyze an image:
```python
results = analyze_wall_space(image_url="your_image_url")
```

2. Get style-based recommendations:
```python
results = analyze_wall_with_style(image_url="your_image_url")
```

## Project Structure

- `furniture_recommender.ipynb`: Main Jupyter notebook containing the implementation
- `sample_wall.jpg`: Sample image for testing

## License

MIT License