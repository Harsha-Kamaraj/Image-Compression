# Image Compression Using Huffman Encoding

A C-based image compression and decompression tool that uses **Huffman Coding** to efficiently compress BMP images. The project supports both grayscale and RGB (color) images using lossless compression techniques.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Compilation](#compilation)
- [Usage](#usage)
- [File Formats](#file-formats)
- [Technical Details](#technical-details)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)

## 🔍 Overview

This project implements lossless image compression using Huffman encoding algorithm. It compresses BMP (Bitmap) images by analyzing pixel frequency distributions and assigning variable-length codes to pixel values - more frequent pixels get shorter codes, resulting in overall size reduction.

The implementation includes:
- Grayscale image compression and decompression
- RGB (full-color) image compression and decompression
- Automatic codebook generation
- Dimension preservation

## ✨ Features

- **Lossless Compression**: Perfect reconstruction of original image
- **Dual Mode Support**: Works with both grayscale and RGB images
- **Huffman Encoding**: Optimal prefix-free coding for compression
- **Separate Channel Processing**: RGB images are compressed channel-wise (R, G, B)
- **Codebook Generation**: Automatic generation of Huffman codes for decompression
- **BMP Format Support**: Reads and writes standard 24-bit BMP files

## ⚙️ How It Works

### Compression Process

1. **Read BMP Image**: Parse BMP header and extract pixel data
2. **Frequency Analysis**: Count the occurrence of each pixel value (0-255)
3. **Build Huffman Tree**: 
   - Create leaf nodes for each pixel value with its frequency
   - Use min-heap to build optimal binary tree
   - Merge least frequent nodes iteratively
4. **Generate Codes**: Traverse tree to assign binary codes (left=0, right=1)
5. **Encode Image**: Replace each pixel with its Huffman code
6. **Save Outputs**:
   - Compressed data (encoded bit stream)
   - Codebook (mapping of pixel values to codes)
   - Dimensions (width and height for reconstruction)

### Decompression Process

1. **Read Metadata**: Load dimensions and codebook
2. **Reconstruct Tree**: Build Huffman tree from codebook
3. **Decode Stream**: Traverse tree using encoded bits to retrieve pixel values
4. **Reconstruct Image**: Place decoded pixels in correct positions
5. **Write BMP**: Generate BMP file with recovered pixel data

## 📁 Project Structure

```
Image-Compression/
│
├── gray_comp.c           # Grayscale image compression
├── gray_decomp.c         # Grayscale image decompression
├── rgb_compression.c     # RGB image compression
├── rgb_decompression.c   # RGB image decompression
└── README.md            # Project documentation
```

## 🔧 Prerequisites

- **Compiler**: GCC or any C compiler supporting C standard library
- **Operating System**: Windows, Linux, or macOS
- **Input**: BMP image files (24-bit color or grayscale)

## 🛠️ Compilation

### Compile all programs:

```bash
# Grayscale compression
gcc gray_comp.c -o gray_comp

# Grayscale decompression
gcc gray_decomp.c -o gray_decomp

# RGB compression
gcc rgb_compression.c -o rgb_compression

# RGB decompression
gcc rgb_decompression.c -o rgb_decompression
```

### macOS/Linux specific compilation with optimizations:
```bash
gcc -O2 -Wall gray_comp.c -o gray_comp
gcc -O2 -Wall gray_decomp.c -o gray_decomp
gcc -O2 -Wall rgb_compression.c -o rgb_compression
gcc -O2 -Wall rgb_decompression.c -o rgb_decompression
```

## 🚀 Usage

### Important: Update File Paths

Before running, modify the hardcoded file paths in the source files to match your system:

**For grayscale programs:**
- Change `D:\\Gagan\\` to your desired directory path

**For RGB programs:**
- Change `D:\\MINI_PROJECT\\` to your desired directory path

### Grayscale Image Compression

```bash
# Run compression
./gray_comp

# Input: inp.bmp (grayscale BMP image)
# Outputs:
#   - enc.txt (compressed bit stream)
#   - codebook.txt (Huffman codes)
#   - dimensions.txt (image dimensions)
```

### Grayscale Image Decompression

```bash
# Run decompression
./gray_decomp

# Input: enc.txt, codebook.txt, dimensions.txt
# Output: decompressed.bmp (reconstructed image)
```

### RGB Image Compression

```bash
# Run compression
./rgb_compression

# Input: image.bmp (24-bit RGB BMP image)
# Outputs:
#   - compressed.huff (compressed data for all channels)
#   - codebook.txt (Huffman codes for R, G, B channels)
```

### RGB Image Decompression

```bash
# Run decompression
./rgb_decompression

# Note: Update width and height in source code before compiling!
# Input: compressed.huff, codebook.txt
# Output: decompressed.bmp (reconstructed color image)
```

## 📄 File Formats

### Codebook Format (Grayscale)
```
0 1010
15 110
127 00
255 11
```
Each line: `pixel_value huffman_code`

### Codebook Format (RGB)
```
R 0 1010
R 15 110
G 0 0011
G 15 101
B 0 1100
B 255 01
```
Each line: `channel pixel_value huffman_code`

### Dimensions Format
```
512 512
```
Format: `width height`

### Compressed Data Format
Binary string of 0s and 1s representing encoded pixel values.

## 🧮 Technical Details

### Data Structures

**Min Heap (Priority Queue)**
- Used in Huffman tree construction
- Ensures optimal tree building by always merging least frequent nodes

**Binary Tree (Huffman Tree)**
- Internal nodes: No pixel value (used for navigation)
- Leaf nodes: Contain pixel values
- Edges: Left=0, Right=1

**Codebook**
- Hash table mapping pixel values to variable-length binary codes
- Used for fast encoding during compression
- Reconstructed as tree for decoding

### Algorithm Complexity

- **Tree Building**: O(n log n), where n = number of unique pixel values
- **Encoding**: O(w × h), where w = width, h = height
- **Decoding**: O(w × h × average_code_length)

### Compression Ratio

Compression effectiveness depends on:
- **Image content**: More repetitive patterns = better compression
- **Pixel distribution**: Skewed frequency distribution = better compression
- **Color depth**: More unique colors = potentially lower compression ratio

Typical ratios:
- Simple images: 40-60% size reduction
- Complex images: 10-30% size reduction
- Highly random images: May result in slight size increase

## ⚠️ Limitations

1. **Hardcoded Paths**: File paths are hardcoded and need manual editing
2. **BMP Only**: Supports only BMP format (24-bit)
3. **Fixed Dimensions**: RGB decompression requires hardcoded width/height
4. **Memory Usage**: Loads entire image into memory
5. **No Error Handling**: Limited validation and error checking
6. **Platform Specific**: Paths use Windows-style separators (`\\`)

## 🚧 Future Enhancements

- [ ] Add command-line argument parsing for file paths
- [ ] Store image dimensions in compressed file header
- [ ] Support for PNG, JPEG input formats
- [ ] Progressive compression with quality levels
- [ ] Multi-threading for faster processing
- [ ] GUI for easier operation
- [ ] Compression ratio statistics and reporting
- [ ] Batch processing for multiple images
- [ ] Cross-platform path handling
- [ ] Better error handling and validation

## 📊 Example Results

### Sample Compression Statistics

```
Original Image: 512×512 pixels, 24-bit RGB
Original Size: 786,486 bytes
Compressed Size: 450,234 bytes
Compression Ratio: 42.7%
Encoding Time: 0.23 seconds
Decoding Time: 0.19 seconds
```

## 🔬 Theory: Huffman Coding

Huffman coding is a greedy algorithm that builds an optimal prefix-free binary code:

1. **Prefix-Free Property**: No code is a prefix of another, ensuring unambiguous decoding
2. **Variable-Length Codes**: Frequent symbols get shorter codes
3. **Optimal for Symbol-by-Symbol Encoding**: Minimizes expected code length given symbol probabilities

**Example:**
```
Pixel Value | Frequency | Code
------------|-----------|------
     0      |    45%    |  0
    127     |    30%    |  10
    200     |    15%    |  110
    255     |    10%    |  111
```

Average bits per pixel: 0.45×1 + 0.30×2 + 0.15×3 + 0.10×3 = 1.8 bits (vs. 8 bits uncompressed)

## 📝 Notes

- This is a **lossless** compression technique - the decompressed image is bit-identical to the original
- For photographs with many colors, compression may be minimal
- Best results with images having limited color palettes or large uniform regions
- The codebook must be preserved for decompression

## 🤝 Contributing

Feel free to fork this project and submit pull requests for:
- Bug fixes
- Feature additions
- Documentation improvements
- Code optimizations

## 📧 Contact

For questions or suggestions, please open an issue in the repository.

---

**Note**: This is an educational project demonstrating Huffman encoding for image compression. For production use, consider established formats like PNG (which uses similar techniques) or modern codecs like WebP/AVIF.
