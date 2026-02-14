========================================================================
    Anthony : PlayStation1/2 Memory Card Utility
========================================================================
What is this software?
    This software reads and writes memory card data for Sony home game
    consoles PlayStation1/2 on a PC.
    It uses the Sony PlayStation3 Memory Card Adaptor CECHZM1 as the adapter
    for reading/writing memory cards.
    Supported memory cards are for PlayStation1/2.
    
Supported OS
    Windows 8 or later
    From ver0.3.0.1, Windows 7 is no longer supported.

Usage
    First, install WinUSB as the driver for CECHZM1.
        Connect CECHZM1 to a USB port; when driver installation is prompted:
            - "Browse my computer for driver software"
            - "Let me pick from a list of device drivers on my computer"
            - Select "Universal Serial Bus controllers"
            - Choose the WinUSB device driver to install

    Next,
    - To use PS1 memory cards, run Anthony.exe.
    - To use PS2 memory cards, run AnthonyPS2.exe.

        To read data from a memory card, click the "from Card" button.
        To load data from a file on the PC, click the "from File" button and select the file.

        To write data to a memory card, after loading data from a card or file click "to Card".
        To save data to the PC, after loading data from a card or file click "to File" and choose the destination.

Supported formats
    Supported PS1 file format: PSM (128 KB).
    Supported PS2 file format: PS2 (8 MB).

Motivation
    Existing similar tools are inconvenient to use on Windows 7 and later.
    Publishing the source code preserves documentation for future reference.

Development environment
    As of Ver0.3.0.3:
        Visual Studio 2022 (17.12.3)
            Additional required installs:
            - Latest v143 build tools C++ ATL (x86 and x64)
            - MSVC v143 - VS 2022 C++ x64/x86 build tools (latest)

Acknowledgments
    PS2 memory card read/write uses code from jimmikaelkael's ps3mca-tool.
