# CNIT 17600 · Unit 10 — Peripherals

Use the host as the reference point. Identify the useful data in each operation and trace its path through an input device, an output device, or a device that supports both directions.

## Key Concepts

### 1. Device roles and human input

- In the lecture model, the basic core includes the CPU, main memory, and power. A peripheral extends the system with functions such as capture, display, printing, storage, or communication. `Input` brings a payload into the host. `Output` sends a payload from the host. A `bidirectional` peripheral supports useful transfers both ways.
- A port or internal interface provides the connection. For example, a barcode reader may use external USB, an internal SSD may use PCIe through an M.2 slot, and an external SSD may use USB. Classify the operation using the payload direction at the host.
- A keyboard reports key events, a mouse typically reports relative motion and button events, and a game controller reports buttons and axes. A touch sensor usually reports position. A graphics tablet reports stylus position and may report pressure. A touchscreen combines a touch sensor for input and a panel for output.
- `USB Human Interface Device (HID)` is a device class. A report descriptor describes the fields in a report, and usages specify meanings such as a key, button, or axis. A barcode reader can present keyboard-style HID reports after decoding a printed symbol.

![Input, output, and bidirectional roles are classified using one host as the reference.](../media/unit-10/device-roles-host-reference.png "Read each payload arrow relative to the host before naming the device's role.")

![Human input devices produce different data described in USB HID reports.](../media/unit-10/human-input-usb-hid.png "Match a button, movement, or coordinate to the data the device reports.")

### 2. Readers, scanners, and sensors

- A compatible optical reader decodes a linear barcode from bars and gaps along one axis or a QR code from a two-dimensional grid. The decoded value can serve as an item identifier in the checkout application.
- A magnetic-stripe reader senses magnetic transitions as the stripe passes a read head. `RFID` uses radio signals to communicate with a compatible tag. A smart card contains a chip and can use electrical contacts or a contactless radio interface. A contactless smart card can also use RFID.
- A paper scanner illuminates the page and digitizes reflected light into pixels. A flatbed moves the scan assembly across a stationary page. A sheet-fed scanner moves the page, and a handheld scanner moves over the target. `Optical Character Recognition (OCR)` estimates a character sequence from the image. Check the text when blur, skew, or poor contrast can change an identifier.
- A camera lens focuses light onto an image sensor. Digitized sensor measurements form an image or video frames. A microphone converts changes in air pressure into an electrical signal. An `analog-to-digital converter (ADC)` samples and quantizes that signal. Software can record the samples or run speech recognition to estimate text or detect a command.
- A `GPS` receiver uses timing information from one-way satellite signals to estimate position and time. An `accelerometer` reports acceleration along the device's axes. A linear-acceleration estimate removes the estimated contribution of gravity. Use GPS for a location estimate and changing accelerometer readings to detect a shake.

![The scanner captures pixels, OCR estimates BOOK 017, and the output is verified.](../media/unit-10/scan-ocr-and-verify.gif "Pause at the pixel image and the recognized text to compare their representations.")

![Optical, magnetic, and radio readers are compared with document scanners.](../media/unit-10/readers-and-scanners.png "Identify what the reader senses and how the scanner acquires an image.")

### 3. Graphics and display properties

- The application requests a view. The graphics stack and driver submit work, and the `GPU` renders a frame into a buffer. The display engine reads the frame and sends the video signal. The panel produces the visible image.
- An integrated GPU commonly shares system RAM. A discrete GPU commonly has local `VRAM`. For a compute job, a GPU can read input buffers, run parallel calculations, and write a result buffer for software to read.
- Screen size measures the physical diagonal. `Resolution` gives the horizontal and vertical pixel counts as `width × height`, and `aspect ratio` describes the shape. Full HD `1,920 × 1,080`, QHD `2,560 × 1,440`, and UHD `3,840 × 2,160` are all `16:9`. Other examples are `1,024 × 768` at `4:3`, `1,920 × 1,200` at `16:10`, and `2,520 × 1,080` at `21:9`. For an ultrawide panel, use the exact resolution to check its ratio.
- `PPI` measures pixels per inch. For square pixels, calculate `sqrt(width² + height²) ÷ diagonal in inches`. A common RGB panel uses red, green, and blue subpixels for each addressable pixel. At eight bits per component, there are `256` codes per channel. In sRGB, `(255, 255, 0)` encodes yellow.
- A `color space`, such as sRGB or Display P3, gives numeric color values a defined meaning. A `gamut` is the range of colors that a space defines or a device can reproduce. `Bit depth` counts the bits used for each component in this lesson. Two displays with the same resolution and bit depth can have different gamuts.
- In an LED-backlit `LCD`, a backlight supplies light and liquid crystal cells control its transmission through color filters. In an `OLED` panel, individually controlled light-emitting elements form the image.

![A GPU renders a buffer and the display engine sends its contents to the panel.](../media/unit-10/graphics-stack-gpu-display.png "Trace the image from rendering to display output.")

![Pixel dimensions, aspect ratio, physical diagonal, and PPI are related but separately labeled.](../media/unit-10/resolution-aspect-ratio-and-ppi.png "Use the physical diagonal when calculating density from a pixel grid.")

![RGB, bit depth, color gamut, LCD panels, and OLED panels describe different display properties.](../media/unit-10/color-depth-gamut-and-panels.png "Use bit depth to discuss code values and gamut to discuss the range of colors.")

### 4. Printer dots and printing methods

- `DPI` counts addressable print-dot positions per inch. In the lecture's binary-dot model, placing dots more densely makes a region appear darker. Compare the spacing of print dots with display pixels using their units. Visual quality also depends on how each device produces detail and tone.
- `Impact printing` uses pressure against an inked ribbon. A daisy wheel or typewriter-style mechanism strikes with a formed character. An impact dot-matrix printer uses selected pins to form patterns and can mark compatible multipart forms through pressure. Inkjet and laser use non-impact mechanisms.
- A `thermal inkjet` uses a heat pulse to form a vapor bubble that pushes a liquid ink droplet through a nozzle. A `piezoelectric inkjet` uses a voltage pulse to deform an actuator that ejects the droplet.
- A `laser printer` first charges a photoconductor drum. Laser exposure changes the charge pattern, and dry toner adheres to the patterned regions to make the image on the drum. An electric field transfers the toner to paper. The fuser applies heat and pressure to bond the toner to the page.

![A laser printing sequence transfers toner from the drum to paper before fusing.](../media/unit-10/laser-printer-process.gif "Locate the toner on each surface and identify the stage that bonds it to the paper.")

![Printer dot positions and impact and non-impact printing mechanisms are compared.](../media/unit-10/printer-dots-and-printing-methods.png "Distinguish addressable dot positions from the size or quality of the rendered image.")

### 5. Storage, network, and combined devices

- In a writable SSD operation, the host sends a new record on a `write`. For a `read`, the host sends a request and the SSD returns the stored record to host memory. Both internal and external writable SSDs support read and write. A read-only medium supplies its recorded data in normal use.
- A network interface supports `TX` and `RX`. On TX, the host's network stack gives data to the interface for transmission over a link such as Ethernet or Wi-Fi. On RX, the interface receives an incoming frame and makes its data available to the host.
- A multifunction device can send scanned images to a host and accept print jobs from it. Scanning is input, printing is output, and the combined unit is bidirectional when both functions are in scope.

## Class Example

### Start a library checkout

- A reader decodes the barcode on a book and sends its identifier to the terminal. The checkout application uses that identifier to look up the catalog record. A touch selection sends a position or event to the terminal, and the panel shows the resulting confirmation.
- If staff need to search a scanned form, the scanner first produces a page image. OCR reads the character patterns and can return a text value such as `BOOK 017`. Staff verify the result against the page before saving or searching for the identifier.

![A reader, touch sensor, and screen exchange different payloads with a library terminal.](../media/unit-10/library-checkout-trace.gif "Use the terminal as the reference point to classify each transfer.")

### Compare display pixels and printer dots

- A `24-inch`, `1,920 × 1,080` display has `sqrt(1,920² + 1,080²) ÷ 24 ≈ 91.8 PPI`. A `24-inch`, `3,840 × 2,160` display has approximately `183.6 PPI`. Both are `16:9`. Doubling both dimensions doubles PPI and multiplies the total pixel count by four.
- On the kiosk's `150 PPI` display, one pixel spans `1/150` inch along an axis. A `600 DPI` printer has `600 ÷ 150 = 4` nominal dot positions across that width. This calculation compares spacing. On the laser receipt, the transfer stage places the toner onto paper, and the fuser bonds it there.

![One worked comparison calculates display PPI and printer dot spacing from DPI.](../media/unit-10/display-pixels-printer-dots.gif "Identify the measured length and the unit being counted in each calculation.")

### Trace the loan record and server reply

- Saving a new record sends the payload `terminal → SSD`. After a successful persistent write, loading that record later sends the payload `SSD → terminal`. The read request itself travels from the terminal to the SSD.
- The terminal sends a search request as `TX` and receives the server's reply as `RX`. The server sees the request arrive as RX and the reply leave as TX. The receipt job leaves the terminal for the printer. If the same unit scans a form, the page image travels back into the terminal.

![A loan record travels to storage and through the network, followed by the server reply.](../media/unit-10/loan-record-server-reply.gif "Label TX and RX from the terminal's point of view at the two network transfers.")

## Common Mistakes

### Fix the reference point and payload

- Name the host and the specific operation. An internal camera still supplies input when its frames enter the host, even if the host sends exposure settings to it. Trace read commands and returned records on separate arrows.
- Classify each function of a combined device before classifying the whole unit. For network directions, state the endpoint you are describing first.

### Identify what each stage produces

- Keep capture and recognition separate. A scanner produces pixels and OCR produces estimated text. A microphone captures sound and an ADC produces samples for recording or recognition. Identify a USB HID report by its descriptor and usages.
- For a GPS position estimate, follow satellite timing signals into the receiver. For a shake, read changes in acceleration along the device's axes. For laser printing, trace the toner from the drum to the paper before discussing the fuser.

![Capture produces a signal or pixels, followed by recognition of symbols or features.](../media/unit-10/capture-versus-recognition.png "Name the representation produced at each stage, then identify where errors can enter.")

### Compare the right specifications

- Use diagonal, pixel grid, aspect ratio, and PPI for their respective quantities. Compare resolution in addressable pixels. Apply bit depth to the separate RGB components and use gamut for the range of reproducible colors.
- Treat DPI and PPI as counts per inch of different elements. A dot-to-pixel spacing ratio describes nominal positions across a length. To compare visible detail or tone, account for how the display and printer render the image.
