
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>JPG to PDF Converter - Free Online Tool</title>

  <meta name="description" content="Convert JPG, JPEG and PNG images into PDF online for free. Select multiple images, preview, arrange and download your PDF easily.">

  <meta name="robots" content="index, follow">

  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f2f5fa;
      color: #222;
      margin: 0;
      padding: 20px;
    }

    .container {
      max-width: 850px;
      margin: 25px auto;
      background: white;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 4px 18px rgba(0,0,0,0.08);
    }

    h1 {
      color: #174ea6;
      text-align: center;
      font-size: 25px;
    }

    .subtitle {
      text-align: center;
      color: #666;
      font-size: 14px;
      margin-bottom: 25px;
    }

    .select-area {
      border: 2px dashed #7ca7d9;
      background: #f8fbff;
      padding: 25px 10px;
      border-radius: 12px;
      text-align: center;
      margin-bottom: 20px;
    }

    button {
      border: none;
      border-radius: 8px;
      padding: 12px 17px;
      margin: 5px;
      cursor: pointer;
      font-size: 14px;
      font-weight: bold;
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .primary {
      background: #1769d2;
      color: white;
    }

    .green {
      background: #16834a;
      color: white;
    }

    .orange {
      background: #e58a16;
      color: white;
    }

    .red {
      background: #d94343;
      color: white;
    }

    .gray {
      background: #e7edf5;
      color: #222;
    }

    .controls {
      text-align: center;
      margin: 20px 0;
    }

    #imageList {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 15px;
      margin-top: 20px;
    }

    .image-card {
      border: 1px solid #ddd;
      border-radius: 10px;
      padding: 10px;
      text-align: center;
      background: #fff;
      overflow: hidden;
    }

    .image-card img {
      width: 100%;
      height: 150px;
      object-fit: contain;
      background: #f5f5f5;
      border-radius: 7px;
    }

    .image-name {
      font-size: 12px;
      overflow-wrap: anywhere;
      margin: 8px 0;
    }

    .image-card button {
      padding: 8px 10px;
      font-size: 12px;
    }

    #status {
      text-align: center;
      color: #1769d2;
      font-weight: bold;
      margin: 15px 0;
    }

    .footer {
      text-align: center;
      margin: 35px auto 10px;
      line-height: 2;
      font-size: 14px;
    }

    .footer a {
      color: #1769d2;
      text-decoration: none;
      margin: 0 5px;
    }

    .footer a:hover {
      text-decoration: underline;
    }

    @media(max-width: 480px) {
      .container {
        padding: 17px;
      }

      h1 {
        font-size: 22px;
      }

      button {
        padding: 11px 13px;
      }
    }
  </style>
</head>

<body>

  <main class="container">

    <h1>JPG to PDF Converter</h1>

    <p class="subtitle">
      Select multiple images and convert them into one PDF.
    </p>

    <div class="select-area">

      <input
        type="file"
        id="fileInput"
        accept="image/jpeg,image/png"
        multiple
        hidden
      >

      <button class="primary" id="selectBtn">
        + Select Images
      </button>

      <p style="font-size:12px;color:#777;">
        Choose JPG, JPEG or PNG images from your device.
      </p>

    </div>

    <div class="controls">

      <button class="gray" id="previewBtn" disabled>
        Preview Images
      </button>

      <button class="red" id="clearBtn" disabled>
        Remove All
      </button>

    </div>

    <p id="imageCount" style="text-align:center;">
      No images selected
    </p>

    <div id="imageList"></div>

    <div class="controls">

      <button class="green" id="convertBtn" disabled>
        Convert to PDF
      </button>

      <button class="primary" id="downloadBtn" disabled>
        Download PDF
      </button>

    </div>

    <p id="status"></p>

    <p style="text-align:center;font-size:12px;color:#777;">
      Your selected images are processed in your browser.
    </p>

  </main>

  <footer class="footer">

    <a href="about.html">About Us</a> |
    <a href="contact.html">Contact Us</a> |
    <a href="privacy.html">Privacy Policy</a> |
    <a href="terms.html">Terms &amp; Conditions</a>

    <p>© 2026 JPG to PDF Converter. All rights reserved.</p>

  </footer>

  <script>
    const fileInput = document.getElementById("fileInput");
    const selectBtn = document.getElementById("selectBtn");
    const previewBtn = document.getElementById("previewBtn");
    const clearBtn = document.getElementById("clearBtn");
    const convertBtn = document.getElementById("convertBtn");
    const downloadBtn = document.getElementById("downloadBtn");
    const imageList = document.getElementById("imageList");
    const imageCount = document.getElementById("imageCount");
    const status = document.getElementById("status");

    let images = [];
    let pdfBlob = null;
    let showPreviews = true;

    selectBtn.addEventListener("click", () => {
      fileInput.click();
    });

    fileInput.addEventListener("change", (event) => {
      const files = Array.from(event.target.files);

      const validFiles = files.filter(file =>
        ["image/jpeg", "image/png"].includes(file.type)
      );

      if (validFiles.length !== files.length) {
        status.textContent =
          "Only JPG, JPEG and PNG images are supported.";
      }

      validFiles.forEach(file => {
        images.push({
          file: file,
          url: URL.createObjectURL(file)
        });
      });

      fileInput.value = "";
      resetPDF();
      renderImages();
    });

    function resetPDF() {
      pdfBlob = null;
      downloadBtn.disabled = true;
      status.textContent = "";
    }

    function renderImages() {
      imageList.innerHTML = "";

      imageCount.textContent =
        images.length === 0
          ? "No images selected"
          : images.length + " image(s) selected";

      previewBtn.disabled = images.length === 0;
      clearBtn.disabled = images.length === 0;
      convertBtn.disabled = images.length === 0;

      if (!showPreviews) return;

      images.forEach((item, index) => {
        const card = document.createElement("div");
        card.className = "image-card";

        const img = document.createElement("img");
        img.src = item.url;
        img.alt = "Selected image " + (index + 1);

        const name = document.createElement("p");
        name.className = "image-name";
        name.textContent = item.file.name;

        const moveUp = document.createElement("button");
        moveUp.className = "gray";
        moveUp.textContent = "↑";
        moveUp.disabled = index === 0;

        moveUp.onclick = () => {
          [images[index - 1], images[index]] =
            [images[index], images[index - 1]];
          resetPDF();
          renderImages();
        };

        const moveDown = document.createElement("button");
        moveDown.className = "gray";
        moveDown.textContent = "↓";
        moveDown.disabled = index === images.length - 1;

        moveDown.onclick = () => {
          [images[index + 1], images[index]] =
            [images[index], images[index + 1]];
          resetPDF();
          renderImages();
        };

        const downloadImage = document.createElement("button");
        downloadImage.className = "primary";
        downloadImage.textContent = "Download Image";

        downloadImage.onclick = () => {
          const link = document.createElement("a");
          link.href = item.url;
          link.download = item.file.name;
          link.click();
        };

        const remove = document.createElement("button");
        remove.className = "red";
        remove.textContent = "Remove";

        remove.onclick = () => {
          URL.revokeObjectURL(item.url);
          images.splice(index, 1);
          resetPDF();
          renderImages();
        };

        card.appendChild(img);
        card.appendChild(name);
        card.appendChild(moveUp);
        card.appendChild(moveDown);
        card.appendChild(downloadImage);
        card.appendChild(remove);

        imageList.appendChild(card);
      });
    }

    previewBtn.addEventListener("click", () => {
      showPreviews = !showPreviews;

      previewBtn.textContent = showPreviews
        ? "Hide Preview"
        : "Preview Images";

      renderImages();
    });

    clearBtn.addEventListener("click", () => {
      images.forEach(item => URL.revokeObjectURL(item.url));

      images = [];
      resetPDF();
      renderImages();
    });

    convertBtn.addEventListener("click", async () => {
      if (images.length === 0) return;

      if (!window.jspdf) {
        status.textContent =
          "PDF library could not load. Please check your internet connection.";
        return;
      }

      convertBtn.disabled = true;
      downloadBtn.disabled = true;
      status.textContent = "Creating your PDF...";

      try {
        const { jsPDF } = window.jspdf;

        const pdf = new jsPDF({
          orientation: "portrait",
          unit: "mm",
          format: "a4"
        });

        for (let i = 0; i < images.length; i++) {
          const img = new Image();
          img.src = images[i].url;

          await new Promise((resolve, reject) => {
            img.onload = resolve;
            img.onerror = reject;
          });

          if (i > 0) {
            pdf.addPage();
          }

          const pageWidth = 210;
          const pageHeight = 297;
          const margin = 10;

          const maxWidth = pageWidth - margin * 2;
          const maxHeight = pageHeight - margin * 2;

          const ratio = Math.min(
            maxWidth / img.width,
            maxHeight / img.height
          );

          const width = img.width * ratio;
          const height = img.height * ratio;

          const x = (pageWidth - width) / 2;
          const y = (pageHeight - height) / 2;

          const format =
            images[i].file.type === "image/png"
              ? "PNG"
              : "JPEG";

          pdf.addImage(
            img,
            format,
            x,
            y,
            width,
            height
          );
        }

        pdfBlob = pdf.output("blob");

        status.textContent =
          "PDF created successfully! You can download it now.";

        downloadBtn.disabled = false;

      } catch (error) {
        console.error(error);
        status.textContent =
          "Could not create PDF. Please try again.";
      }

      convertBtn.disabled = images.length === 0;
    });

    downloadBtn.addEventListener("click", () => {
      if (!pdfBlob) return;

      const url = URL.createObjectURL(pdfBlob);
      const link = document.createElement("a");

      link.href = url;
      link.download = "converted-images.pdf";
      link.click();

      setTimeout(() => URL.revokeObjectURL(url), 1000);
    });

  </script>
<footer style="text-align:center;padding:25px;background:#f1f5f9;margin-top:30px;">
  <a href="about.html">About Us</a> |
  <a href="contact.html">Contact Us</a> |
  <a href="privacy.html">Privacy Policy</a> |
  <a href="terms.html">Terms & Conditions</a>
  <p>© 2026 JPG to PDF Converter</p>
</footer>
</html>

