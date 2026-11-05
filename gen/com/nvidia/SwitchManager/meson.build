# Generated file; do not modify.
subdir('CarriedNetworks')
subdir('ControlPlaneQoS')
subdir('ControlPlaneQoSState')
subdir('Device')
subdir('Manager')
subdir('Uplink')

sdbusplus_current_path = 'com/nvidia/SwitchManager'

generated_sources += custom_target(
    'com/nvidia/SwitchManager__cpp'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager.errors.yaml',
    ],
    output: [
        'error.cpp',
        'error.hpp',
    ],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'cpp',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../yaml',
        'com/nvidia/SwitchManager',
    ],
    install: should_generate_cpp,
    install_dir: [
        false,
        get_option('includedir') / sdbusplus_current_path,
    ],
    build_by_default: should_generate_cpp,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/CarriedNetworks__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/CarriedNetworks.interface.yaml',
    ],
    output: ['CarriedNetworks.md'],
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
        'com/nvidia/SwitchManager/CarriedNetworks',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/ControlPlaneQoS__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/ControlPlaneQoS.interface.yaml',
    ],
    output: ['ControlPlaneQoS.md'],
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
        'com/nvidia/SwitchManager/ControlPlaneQoS',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/ControlPlaneQoSState__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/ControlPlaneQoSState.interface.yaml',
    ],
    output: ['ControlPlaneQoSState.md'],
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
        'com/nvidia/SwitchManager/ControlPlaneQoSState',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/Device__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/Device.interface.yaml',
    ],
    output: ['Device.md'],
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
        'com/nvidia/SwitchManager/Device',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/Manager__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/Manager.interface.yaml',
    ],
    output: ['Manager.md'],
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
        'com/nvidia/SwitchManager/Manager',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/nvidia/SwitchManager/Uplink__markdown'.underscorify(),
    input: [
        '../../../../yaml/com/nvidia/SwitchManager/Uplink.interface.yaml',
    ],
    output: ['Uplink.md'],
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
        'com/nvidia/SwitchManager/Uplink',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

