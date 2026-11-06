# Generated file; do not modify.
subdir('DriverState')
subdir('PState')

sdbusplus_current_path = 'com/nvidia/Gpu'

generated_markdown += custom_target(
    'com/nvidia/Gpu/DriverState__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/Gpu/DriverState.interface.yaml',
    ],
    output: ['DriverState.md'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'markdown',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../yaml',
        'com/nvidia/Gpu/DriverState',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/Gpu/PState__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/Gpu/PState.interface.yaml',
    ],
    output: ['PState.md'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'markdown',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../yaml',
        'com/nvidia/Gpu/PState',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

