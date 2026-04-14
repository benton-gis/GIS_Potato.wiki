## Introduction
Script to sharpen Tiff images output from Agisoft 2.2.2

Best practive when processing imagery for Surface from Motion (SfM) is to carryout the least amount of post processing as possible. At a minimum only adjust Exposure and WB. Do not sharpen or adjust tone control. Only use Adobe Lightroom if you have no other options.

This approach outputs tiffs that require sharpening. The following describes how this can be acheived.
## Setup Python Environment
<pre>conda config --set channel_priority strict
conda config --add channels conda-forge
conda create -n ortho_env -c conda-forge
conda install -n ortho_env -c conda-forge gdal numpy scipy</pre>

## Script
Copy and save this script and run from ortho_env.
<pre>
import os
from osgeo import gdal
import numpy as np
from scipy.ndimage import convolve, binary_dilation

# ---------------- CONFIG ----------------

input_dir = r'H:\_RPA_Processing\Stage2\CATTERICK\ORTHO_TILE'
output_dir = r'H:\_RPA_Processing\Stage2\CATTERICK\ORTHO_TILE_CONVO_SHARPENED_MEDIUM'

# Number of pixels around tile edges to leave UNCHANGED
EDGE_BUFFER = 2  # increase to 3–4 for strong sharpening

# ------------- SHARPENING KERNEL --------------
kernel = np.array([[0, -1, 0],
                   [-1, 5, -1],
                   [0, -1, 0]], dtype=np.float32)
# ---------------------------------------------

gdal.UseExceptions()
os.makedirs(output_dir, exist_ok=True)


def clip_to_dtype(array, gdal_dtype):
    name = gdal.GetDataTypeName(gdal_dtype)

    if name == "Byte":
        return np.clip(array, 0, 255)
    elif name == "UInt16":
        return np.clip(array, 0, 65535)
    elif name == "Int16":
        return np.clip(array, -32768, 32767)
    elif name == "UInt32":
        return np.clip(array, 0, 4294967295)
    elif name == "Int32":
        return np.clip(array, -2147483648, 2147483647)
    else:
        return array


def sharpen_raster(in_path, out_path):
    src = gdal.Open(in_path, gdal.GA_ReadOnly)
    if src is None:
        print(f"⚠️ Skipping unreadable file: {in_path}")
        return

    driver = gdal.GetDriverByName("GTiff")
    band0 = src.GetRasterBand(1)

    dst = driver.Create(
        out_path,
        src.RasterXSize,
        src.RasterYSize,
        src.RasterCount,
        band0.DataType,
        options=[
            "COMPRESS=LZW",
            "TILED=YES",
            "BIGTIFF=IF_SAFER"
        ]
    )

    dst.SetProjection(src.GetProjection())
    dst.SetGeoTransform(src.GetGeoTransform())

    if src.GetGCPCount() > 0:
        dst.SetGCPs(src.GetGCPs(), src.GetGCPProjection())

    rows, cols = src.RasterYSize, src.RasterXSize

    for b in range(1, src.RasterCount + 1):
        in_band = src.GetRasterBand(b)
        out_band = dst.GetRasterBand(b)

        data = in_band.ReadAsArray().astype(np.float32)
        nodata = in_band.GetNoDataValue()
        dtype = in_band.DataType

        # Build NoData mask
        if nodata is not None:
            nodata_mask = (data == nodata)
            nodata_mask = binary_dilation(nodata_mask, iterations=1)
            cval = nodata
        else:
            nodata_mask = None
            cval = 0

        # Convolution
        sharpened = convolve(
            data,
            kernel,
            mode="constant",
            cval=cval
        )

        sharpened = np.nan_to_num(sharpened, nan=cval)

        # Restore NoData
        if nodata_mask is not None:
            sharpened[nodata_mask] = nodata

        # ---- CRITICAL FIX: protect tile edges ----
        e = EDGE_BUFFER
        if e > 0:
            sharpened[:e, :] = data[:e, :]
            sharpened[-e:, :] = data[-e:, :]
            sharpened[:, :e] = data[:, :e]
            sharpened[:, -e:] = data[:, -e:]

        sharpened = clip_to_dtype(sharpened, dtype)

        out_band.DeleteNoDataValue()
        if nodata is not None:
            out_band.SetNoDataValue(float(nodata))

        out_band.WriteArray(sharpened)
        out_band.FlushCache()

    dst.FlushCache()
    src = None
    dst = None

    print(f"✅ Sharpened (no grid): {os.path.basename(in_path)}")


# --------- PROCESS ALL FILES ----------
for fname in os.listdir(input_dir):
    if not fname.lower().endswith((".tif", ".tiff", ".img")):
        continue

    in_file = os.path.join(input_dir, fname)
    out_file = os.path.join(output_dir, f"sharpened_{fname}")

    sharpen_raster(in_file, out_file)
</pre>

## Run FME to create ECW
