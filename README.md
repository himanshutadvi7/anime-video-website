<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Anime Video Upload</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #0f172a;
      color: white;
      margin: 0;
      padding: 20px;
    }

    h1 {
      text-align: center;
      color: #38bdf8;
    }

    .search-box {
      width: 100%;
      padding: 10px;
      margin-bottom: 20px;
      font-size: 16px;
      border-radius: 6px;
      border: none;
    }

    .upload-box {
      background: #1e293b;
      padding: 15px;
      border-radius: 10px;
      margin-bottom: 20px;
    }

    .video-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
    }

    .video-card {
      background: #020617;
      padding: 10px;
      border-radius: 10px;
    }

    video {
      width: 100%;
      border-radius: 8px;
    }

    .video-title {
      margin-top: 5px;
      text-align: center;
    }
  </style>
</head>

<body>

  <h1>Anime Video Upload</h1>

  <!-- Search Bar -->
  <input 
    type="text" 
    class="search-box" 
    id="searchInput" 
    placeholder="Search anime..."
    onkeyup="searchVideo()"
  >

  <!-- Upload Section -->
  <div class="upload-box">
    <input type="text" id="videoTitle" placeholder="Enter anime name">
    <br><br>
    <input type="file" id="videoFile" accept="video/*">
    <br><br>
    <button onclick="uploadVideo()">Upload Video</button>
  </div>

  <!-- Video Display -->
  <div class="video-list" id="videoList"></div>

  <script>
    function uploadVideo() {
      const title = document.getElementById("videoTitle").value;
      const file = document.getElementById("videoFile").files[0];

      if (!title || !file) {
        alert("Please enter title and select a video");
        return;
      }

      const videoURL = URL.createObjectURL(file);

      const videoCard = document.createElement("div");
      videoCard.className = "video-card";

      videoCard.innerHTML = `
        <video controls>
          <source src="${videoURL}" type="video/mp4">
        </video>
        <div class="video-title">${title}</div>
      `;

      document.getElementById("videoList").appendChild(videoCard);

      document.getElementById("videoTitle").value = "";
      document.getElementById("videoFile").value = "";
    }

    function searchVideo() {
      const input = document.getElementById("searchInput").value.toLowerCase();
      const videos = document.getElementsByClassName("video-card");

      for (let i = 0; i < videos.length; i++) {
        const title = videos[i].innerText.toLowerCase();
        videos[i].style.display = title.includes(input) ? "block" : "none";
      }
    }
  </script>

</body>
</html>
