#
# build script written by : Michael Brockus.
# github repo author: Mike Karlesky, Mark VanderVoord, Greg Williams.
#
# license: MIT
#
project('cmock', 'c',
    license: 'MIT',
    meson_version: '>=0.53.0',
    subproject_dir : 'vendor',
    default_options: ['werror=true', 'c_std=c11']
)

unity_dep = dependency('unity', fallback: ['unity', 'unity_dep'])

subdir('src')
cmock_dep = declare_dependency(link_with: cmock_lib, include_directories: cmock_dir)

# Generator exported for consumers that use CMock as a Meson subproject.
#
# Example:
#
#   cmock_project = subproject('cmock')
#   cmock_dep = cmock_project.get_variable('cmock_dep')
#   cmock_generator = cmock_project.get_variable('cmock_generator')
#
#   generated_mocks = cmock_generator.process(
#     files(
#       'include/foo.h',
#       'include/bar.h',
#     ),
#     extra_args: [
#       '-o',
#       meson.current_source_dir() / 'cmock.yml',
#     ],
#   )
#
#   test_exe = executable(
#     'unit_tests',
#     [
#       'test_module.c',
#       '../src/module.c',
#       generated_mocks,
#     ],
#     dependencies: cmock_dep,
#   )
#
# Limitations:
# - The mock_path, mock_prefix, and mock_suffix settings supplied through
#   extra_args or a CMock configuration file are overridden so that the
#   generated filenames match the outputs declared to Meson.
# - Input headers processed for the same build target must have unique
#   basenames, because generated output names are based on @BASENAME@.
#
# Configuration options:
# The generated mock filename prefix and suffix can be configured when
# loading the CMock subproject:
#
#   cmock_project = subproject(
#     'cmock',
#     default_options: [
#       'mock_prefix=<prefix>',
#       'mock_suffix=<suffix>',
#     ],
#   )
#
mock_prefix = get_option('mock_prefix')
mock_suffix = get_option('mock_suffix')
cmock_generator = generator(
  find_program('lib/cmock.rb', native: true),
  output: [
    mock_prefix + '@BASENAME@' + mock_suffix + '.h',
    mock_prefix + '@BASENAME@' + mock_suffix + '.c',
  ],
  arguments: [
    '@EXTRA_ARGS@',
    # Keep these options after @EXTRA_ARGS@ so they override conflicting
    # values supplied directly or loaded from a CMock configuration file.
    '--mock_path=@BUILD_DIR@',
    '--mock_prefix=' + mock_prefix,
    '--mock_suffix=' + mock_suffix,
    '@INPUT@',
  ],
)
