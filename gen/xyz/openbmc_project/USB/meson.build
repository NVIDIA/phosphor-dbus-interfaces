# Generated file; do not modify.
subdir('Gadget')
subdir('NetworkEndpoint')

sdbusplus_current_path = 'xyz/openbmc_project/USB'

generated_markdown += custom_target(
    'xyz/openbmc_project/USB/Gadget__markdown'.underscorify(),
    input: [
        '../../../../yaml/xyz/openbmc_project/USB/Gadget.interface.yaml',
    ],
    output: ['Gadget.md'],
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
        'xyz/openbmc_project/USB/Gadget',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/USB/NetworkEndpoint__markdown'.underscorify(),
    input: [
        '../../../../yaml/xyz/openbmc_project/USB/NetworkEndpoint.interface.yaml',
    ],
    output: ['NetworkEndpoint.md'],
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
        'xyz/openbmc_project/USB/NetworkEndpoint',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

