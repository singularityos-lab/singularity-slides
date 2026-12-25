project('singularity-slides', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-slides"', language: 'c')
add_project_arguments('-w', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  cc         = meson.get_compiler('c')
  gee_dep    = dependency('gee-0.8')
  gio_dep    = dependency('gio-2.0')
  xml_dep    = dependency('libxml-2.0')
  zlib_dep   = dependency('zlib')
  gtk_dep    = dependency('sit-1')
  pango_dep  = dependency('pangocairo')
  gst_dep    = dependency('gstreamer-1.0')
  gst_app_dep = dependency('gstreamer-app-1.0')
  gst_video_dep = dependency('gstreamer-video-1.0')
  json_dep = dependency('json-glib-1.0')
  soup_dep = dependency('libsoup-3.0')
  math_dep   = cc.find_library('m')

  core = files(
    'legacy/src/model/theme.vala',
    'legacy/src/model/chart_math.vala',
    'legacy/src/model/text.vala',
    'legacy/src/model/element.vala',
    'legacy/src/model/shape_effects.vala',
    'legacy/src/model/effects.vala',
    'legacy/src/model/review.vala',
    'legacy/src/model/objects.vala',
    'legacy/src/model/diagram.vala',
    'legacy/src/model/pathops.vala',
    'legacy/src/model/outline.vala',
    'legacy/src/model/accessibility.vala',
    'legacy/src/model/thesaurus.vala',
    'legacy/src/model/speech_coach.vala',
    'legacy/src/model/design_ideas.vala',
    'legacy/src/model/live_merge.vala',
    'legacy/src/model/slide.vala',
    'legacy/src/model/presentation.vala',
    'legacy/src/model/factory.vala',
    'legacy/src/model/templates.vala',
    'legacy/src/model/edits.vala',
    'legacy/src/model/versions.vala',
    'legacy/src/model/personal_templates.vala',
    'legacy/src/model/document.vala',
    'legacy/src/io/zip.vala',
    'legacy/src/io/aes.vala',
    'legacy/src/io/office_crypto.vala',
    'legacy/src/io/odf_crypto.vala',
    'legacy/src/io/xml.vala',
    'legacy/src/io/chart_workbook.vala',
    'legacy/src/io/pptx_common.vala',
    'legacy/src/io/pptx_transitions.vala',
    'legacy/src/io/pptx_ink.vala',
    'legacy/src/io/equation_codec.vala',
    'legacy/src/io/pptx_reader.vala',
    'legacy/src/io/pptx_writer.vala',
    'legacy/src/io/odp_common.vala',
    'legacy/src/io/odp_reader.vala',
    'legacy/src/io/odp_writer.vala',
  )

  render = files(
    'legacy/src/render/preset_data.vala',
    'legacy/src/render/presets.vala',
    'legacy/src/render/geometry.vala',
    'legacy/src/render/images.vala',
    'legacy/src/render/charts.vala',
    'legacy/src/render/chart_bridge.vala',
    'legacy/src/render/renderer.vala',
    'legacy/src/render/player.vala',
    'legacy/src/render/media_art.vala',
    'legacy/src/render/media_probe.vala',
    'legacy/src/render/shape_ops.vala',
    'legacy/src/render/text_effects.vala',
    'legacy/src/render/morph.vala',
    'legacy/src/render/print_layout.vala',
    'legacy/src/render/show_export.vala',
    'legacy/src/render/exporter.vala',
    'legacy/src/render/gif_encoder.vala',
    'legacy/src/render/video_encoder.vala',
    'legacy/src/render/audio_recorder.vala',
    'legacy/src/render/speech.vala',
    'legacy/src/render/screen_recorder.vala',
    'legacy/src/render/camera_recorder.vala',
    'legacy/src/render/model3d.vala',
    'legacy/src/render/font_embed.vala',
  )

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core_deps = [libsingularity_dep, gee_dep, gio_dep, xml_dep, zlib_dep, math_dep, gtk_dep, pango_dep, gst_dep, gst_app_dep, gst_video_dep, json_dep]

  model_test = executable('slides-model-test',
    core + render + files('legacy/tests/model_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('model', model_test)

  pptx_test = executable('slides-pptx-test',
    core + render + files('legacy/tests/pptx_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('pptx', pptx_test, workdir: meson.current_source_dir() / 'tests')

  odp_test = executable('slides-odp-test',
    core + render + files('legacy/tests/odp_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('odp', odp_test, workdir: meson.current_source_dir() / 'tests')

  fidelity_test = executable('slides-fidelity-test',
    core + render + files('legacy/src/ui/live_session.vala', 'legacy/tests/fidelity_test.vala'),
    dependencies: core_deps + [soup_dep],
    vala_args: ['--pkg', 'zlib'],
  )
  test('fidelity', fidelity_test, workdir: meson.current_source_dir() / 'tests', timeout: 120)

  render_test = executable('slides-render-test',
    core + render + files('legacy/tests/render_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('render', render_test)


  gnome = import('gnome')
  resources = gnome.compile_resources(
    'singularity-slides-resources',
    'resources/dev.sinty.slides.gresource.xml',
    source_dir: meson.current_source_dir() / 'data' / 'icons',
  )

  ui = files(
    'legacy/src/ui/canvas.vala',
    'legacy/src/ui/text_editor.vala',
    'legacy/src/ui/thumbnails.vala',
    'legacy/src/ui/inspector.vala',
    'legacy/src/ui/animations.vala',
    'legacy/src/ui/ribbon.vala',
    'legacy/src/ui/dialogs.vala',
    'legacy/src/ui/presenter.vala',
    'legacy/src/ui/window.vala',
    'legacy/src/ui/agent_intents.vala',
    'legacy/src/ui/app.vala',
    'legacy/src/ui/cloud_actions.vala',
    'legacy/src/ui/formula_bridge.vala',
    'legacy/src/ui/print_source.vala',
    'legacy/src/ui/galleries.vala',
    'legacy/src/ui/comments.vala',
    'legacy/src/ui/deck_dialogs.vala',
    'legacy/src/ui/language_tools.vala',
    'legacy/src/ui/outline_panel.vala',
    'legacy/src/ui/live_session.vala',
    'legacy/src/ui/collab_bus.vala',
  )

  executable('singularity-slides',
    core + render + ui + files('legacy/src/ui/main.vala') + [resources],
    dependencies: core_deps + [libsingularity_dep, soup_dep],
    vala_args: ['--pkg', 'zlib'],
    install: true
  )

  ui_test = executable('slides-ui-test',
    core + render + ui + files('legacy/tests/ui_test.vala') + [resources],
    dependencies: core_deps + [libsingularity_dep, soup_dep],
    vala_args: ['--pkg', 'zlib'],
  )
  test('ui', ui_test, env: ['MALLOC_PERTURB_=165', 'GSETTINGS_BACKEND=memory', 'DISPLAY=', 'WAYLAND_DISPLAY='], timeout: 120)
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  headers = run_command('pkg-config', '--cflags-only-I', 'gobject-2.0', 'librsvg-2.0', 'libxml-2.0', 'gstreamer-1.0', 'gstreamer-app-1.0', 'gstreamer-video-1.0',
    check: true).stdout().strip()
  build_env = environment()
  build_env.prepend('CPATH', headers.replace('-I', '').replace(' ', ':'))
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-slides', check: true)
  custom_target('singularity-slides',
    output: 'singularity-slides',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-slides',
              '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
    env: build_env,
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-slides',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif
if not get_option('legacy_vala')
  install_subdir('data/icons/symbolic',
    install_dir: get_option('datadir') / 'singularity-slides' / 'icons' / 'hicolor' / 'scalable' / 'actions',
    strip_directory: true
  )
endif

install_data('data/dev.sinty.slides.desktop',
  install_dir: get_option('datadir') / 'applications'
)
install_data('data/dev.sinty.slides.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)
install_data('data/dev.sinty.slides.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)
install_data('data/dev.sinty.slides.open.ini',
  install_dir: get_option('datadir') / 'singularity' / 'files-actions'
)
install_data('data/icons/dev.sinty.slides.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.slides.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/capabilities/dev.sinty.Collab.Presentation1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities')

slides_service_conf = configuration_data()
slides_service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.slides.service.in',
  output: 'dev.sinty.slides.service',
  configuration: slides_service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
