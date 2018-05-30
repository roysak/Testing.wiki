<html>
  <head>
    <title>VR View - gallery example</title>
    <meta name=viewport content="width=device-width, initial-scale=1">
    <meta charset="utf-8" />
    <style>
    </style>
  </head>
  <body>
    Welcome to the Testing wiki!
    <div id="vrview"></div>
    <script src="js/vrview.js"></script>
    <script>
		var vrView;

		function onLoad() {
		  vrView = new VRView.Player('#vrview', {
			width: '100%',
			height: 480,
			image: 'img/taj-mahal.jpg',
			preview: 'img/taj-mahal.jpg',
			is_stereo: false,
			is_autopan_off: true,
			is_vr_off: false
		  });
		}

		window.addEventListener('load', onLoad);

	</script>
  </body>
</html>