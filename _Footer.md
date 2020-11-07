- api
    ```python
    icu_lib = unreal.UEPyICUBPLibrary

    icu_lib.log_error_on_screen("error")
    icu_lib.log_info_on_screen("info")
    icu_lib.log_warn_on_screen("warn")
    file_list = icu_lib.open_file_dialog("title","d:/","*")
    icu_lib.set_switch_parameter(
        material_instance,
        "switch_param_name",
        True, # enable swtich
        True # set switch value to true
    )
    ```