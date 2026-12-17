application_id = 'io.github.yusyel.ShelfilyDesktop'

# The scalable SVG uses plain geometry only (no clip paths, transforms or
# gradients), so nanosvg-based renderers (e.g. the fuzzel launcher) draw it
# correctly; install it alongside the fixed-size PNGs generated from it.
scalable_dir = 'hicolor' / 'scalable' / 'apps'
install_data(
  scalable_dir / ('@0@.svg').format(application_id),
  install_dir: get_option('datadir') / 'icons' / scalable_dir
)

symbolic_dir = 'hicolor' / 'symbolic' / 'apps'
install_data(
  symbolic_dir / ('@0@-symbolic.svg').format(application_id),
  install_dir: get_option('datadir') / 'icons' / symbolic_dir
)

foreach size_dir : ['64x64', '128x128', '256x256', '512x512']
  png_dir = 'hicolor' / size_dir / 'apps'
  install_data(
    png_dir / ('@0@.png').format(application_id),
    install_dir: get_option('datadir') / 'icons' / png_dir
  )
endforeach

configure_file(
  input: 'hicolor' / '512x512' / 'apps' / ('@0@.png').format(application_id),
  output: '@0@.png'.format(application_id),
  copy: true,
  install: true,
  install_dir: get_option('datadir') / 'pixmaps'
)
