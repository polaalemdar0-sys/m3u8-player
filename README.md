<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Canlı Yayın</title>

  <!-- 30 saniyede bir yenile -->
  <meta http-equiv="refresh" content="30">

  <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>

  <style>
    body {
      margin: 0;
      background: black;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
    }

    video {
      width: 90%;
      max-width: 900px;
      border-radius: 15px;
    }
  </style>
</head>
<body>

<video id="video" controls autoplay></video>

<script>
const video = document.getElementById("video");

const url = "https://euc12.playlist.live-video.net/v1/playlist/CuIFfhE8vCQ34fP0kws1eLUwhyWUSRajYuLCywt_mzyVaHqmeUuJLiJKy5xKBt6v-KsnVLF0UzEPL2FynqT3bCIfhHfnOexou5eko6VuBJOi3FyOPtNbRR4EVaYI6xsQQBf7f5YjWeQc37DFdBIRkqXMuJ9Oy0b0Z0kHmFOUGXl5i8mAtjzqC43gS4e68gqsA8_grh1OOdlsWxqHkjYCogdRa_ojFXrL5ptWE8YYopViFxRJRLmVfaoWp4BDDuI-nterhQcksIxqJmKJD-V2SNEgD7X55oCc-3TIStjKEJPK2LYECTKoUtEusUn2VpvljU8qXcgZCTQxLMhzXIXWm4_5c5HMMnO3QMaDsle8cVaN2eFoxK2FR51JyKesiWG1u4ApVLxpDqLhvVWy3H08Q-rL7_GO96Udhwc-eFc1Kbr3AiH2u5a3yWRaQweBa-qylTK_ebtk_sCgysxiGSlLiJparNMt5SVBt-YnHn_FWmuXbub5XSUQ-ZzwJ2AOcSejsiZft3ogGVTjDLMUN_I39nf-Pc1sM5OsXQbY2KoVmxA68Ut33dqCj-mUk6UbpeuRdXpQBVgZDANhkEwLl1wTV9Q6y2VW6jWj4OeOcYuX3z5V7SuS-lid4D60tw7pM-gmnmSyppCT4jhQtqdIs1w_fIAeMdTsilGQup7udWlNuDt-W4zn1DsFbfYz4zdAOkkJ2JVUbUIeLwz-VnX276yIdrykC1no-iEkxH_FAHNOdEuP-rTosaHUbbTef4siJ9ekGgsPQq0aU31Bf9KV1VB-VTD__aE2F2Ls4UEu6F7GGh0Ll2MdpOVS1mFZjQCR3uQmBy03KfM5kwIV8BtjjnpHy3M-WIJafC65w9qxrOQKjEKnzG1J-3U8mnBIkhsCyiKwY9mO7eZJ4O4yLNZH1aDIFSEnBuj8rNaBFzdmZcO4D3U8dkHHsw11OvjMYETqNxyvgY5XqW0NZme1bvPJr54SO9nmPqszGgyFQhSPXpn1BT1AC7UgASoJZXUtd2VzdC0yMLIO.m3u8";

if (Hls.isSupported()) {
  const hls = new Hls();
  hls.loadSource(url);
  hls.attachMedia(video);
} else if (video.canPlayType("application/vnd.apple.mpegurl")) {
  video.src = url;
}
</script>

</body>
</html>
