Requirements
------------

Supported OS
^^^^^^^^^^^^

Xmipp has been tested on the following operating systems:

- **Ubuntu**: 20.04, 22.04, 24.04
- **CentOS**: 7

Other Linux systems may work but are not officially supported. Compilation and execution might not be straightforward.

Hardware requirements
^^^^^^^^^^^^^^^^^^^^^

- At least **2 CPU cores** are required.
- On some virtual machine tools only one is assigned by default. Please check and ensure at least two processors are assigned.

Installing dependencies with the Xmipp Conda environment (recommended)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Xmipp can automatically install and manage its software dependencies inside a dedicated Conda environment named ``xmipp3``. This avoids having to manually install the required libraries and packages on the host operating system.

To enable this feature, add the following option to your Scipion configuration file (``scipion.conf``):

.. code-block:: ini

   XMIPP3_INSTALL_CONDA_DEPENDENCIES=ON

When enabled, Xmipp will automatically create and configure the ``xmipp3`` environment and install the required dependencies during its installation process.

All Xmipp dependencies are managed within this environment, keeping them isolated from the system and from Scipion's main Conda environment.

.. note::

   This is the recommended installation method. In future releases, this option will be enabled by default, so no additional configuration will be necessary.

Software dependencies using system requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you are not using the dedicated Xmipp Conda environment, the following system dependencies must be installed manually before building Xmipp.

Compiler
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Xmipp requires a **C++17 compatible compiler**.

We only officially support GCC and require **GCC >= 9**.

Some users have reported successfully compiling Xmipp with Clang >= 5.0, but it is not officially supported.

.. note::

   If compiling with CUDA, a `compatible compiler <https://gist.github.com/ax3l/9489132>`_ must be available.

CMake
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Xmipp requires **CMake >= 3.18 and < 4**.

CUDA (optional)
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Supported versions: **11.0 – 13**. By default, Xmipp attempts to automatically detect a CUDA installation.

- We recommend using the newest version available for your operating system.
- Installation guide: `CUDA Toolkit Archive <https://developer.nvidia.com/cuda-toolkit-archive>`_
- CUDA compiler compatibility (`reference <https://stackoverflow.com/questions/6622454/cuda-incompatible-with-gcc-version>`_)

Manual configuration is possible if needed:

To activate/deactivate CUDA compilation:

- XMIPP_USE_CUDA (xmipp.conf): ``XMIPP_USE_CUDA=ON``
- XMIPP3_XMIPP_USE_CUDA (environment): ``export XMIPP3_XMIPP_USE_CUDA=ON``

To specify the CUDA compiler (nvcc):

- CMAKE_CUDA_COMPILER (xmipp.conf): ``CMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc``
- XMIPP_CUDA_BIN (Scipion configuration file): ``CUDA_BIN=/usr/local/cuda/bin/``
- XMIPP3_CMAKE_CUDA_COMPILER (environment): ``export XMIPP3_CMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc``

To define a specific host compiler:

- CMAKE_CUDA_HOST_COMPILER (xmipp.conf): ``CMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc``
- XMIPP3_CMAKE_CUDA_HOST_COMPILER (environment): ``export XMIPP3_CMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc``

To manually set CUDA libraries path:

- XMIPP_CUDA_LIB (Scipion configuration file): ``XMIPP_CUDA_LIB=/usr/local/cuda/lib64``

Refer to the `configuration page <https://i2pc.github.io/docs/Utils/ConfigurationF/index.html#configuration-file>`_ for additional details.

CUDA compiler compatibility
""""""""""""""""""""""""""""""""""""""""""""""""""""""""
The following table shows the maximum supported GCC version for each CUDA release:

.. list-table::
   :header-rows: 0
   :widths: 50 50

   * - CUDA version
     - Max supported GCC version
   * - 13.0, 13.1
     - 15
   * - 12.8, 12.9
     - 14
   * - 12.4, 12.5, 12.6
     - 13.2
   * - 12.1, 12.2, 12.3
     - 12.2
   * - 12
     - 12.1
   * - 11.4.1+, 11.5, 11.6, 11.7, 11.8
     - 11
   * - 11.1, 11.2, 11.3, 11.4.0
     - 10
   * - 11
     - 9

.. warning::

   CUDA 11.5 is not compatible with GCC 9. Please change one of them if you encounter errors.

Manual dependency installation
""""""""""""""""""""""""""""""""""""""""""""""""""""""""
The following packages must be installed before building Xmipp when not using the dedicated Xmipp Conda environment:

- ``gcc``, ``g++`` — C and C++ compilers
- ``cmake (>=3.18,<4)`` — cross-platform build system
- ``git`` — version control system
- ``zlib`` — compression library
- ``fftw (>=3)`` — FFT library
- ``hdf5 (1.8 <= version <=1.12.2)`` — HDF5 library
- ``openmpi`` development libraries
- ``sqlite (>=3)`` — SQLite database
- ``libtiff`` — TIFF image support
- ``libjpeg`` — JPEG support (Ubuntu: ``libjpeg-dev`` / RHEL: ``libjpeg-turbo-devel``)
- ``openjdk (<=11)`` — Java Development Kit
- ``python3-dev`` and ``python3-numpy`` — Python 3 development headers and NumPy
- ``libcrypt-dev`` — Cryptography library needed for newer Ubuntu versions


Ubuntu/Debian
"""""""""""""

.. code-block:: bash

   sudo apt install -y gcc g++ cmake git libfftw3-dev libopenmpi-dev libhdf5-dev libtiff5-dev libsqlite3-dev libjpeg-dev python3-dev python3-numpy default-jdk zlib1g-dev libcrypt-dev

CentOS/RHEL
"""""""""""

.. note::

   On CentOS 7, the default GCC version is not compatible with Xmipp.
   You can enable a newer GCC version with:

   .. code-block:: bash

      yum install centos-release-scl
