你可以通过 `QQtoExcel -h` 来获取相关 CIL 参数信息与帮助

```bash
usage: QQtoExcel [-h] [--file_path FILE_PATH] [--sheet_name SHEET_NAME] [--rule_string RULE_STRING] [--time_list_out]
                 [--name_list_out] [--uid_list_out] [--cont_list_out] [--cont_nil_out] [--time_row_text TIME_ROW_TEXT]
                 [--name_row_text NAME_ROW_TEXT] [--uid_row_text UID_ROW_TEXT] [--cont_row_text CONT_ROW_TEXT]
                 [--multi_sheet_export MULTI_SHEET_EXPORT] [--out_type OUT_TYPE] [--export_format EXPORT_FORMAT]
                 qq_chat_route

positional arguments:
  qq_chat_route         导出的QQ聊天记录文件路径

optional arguments:
  -h, --help            show this help message and exit
  --file_path FILE_PATH, -f FILE_PATH
                        保存转换后的Excel表格目录
  --sheet_name SHEET_NAME, -sn SHEET_NAME
                        工作表的名字(留空则使用[消息对象]，同时可用的参数：[消息分组]、[消息对象]作为规则宏)
  --rule_string RULE_STRING, -rs RULE_STRING
                        自定义文件名规则(留空则使用默认规则，同时可用的参数：[消息分组]、[消息对象]作为规则宏)
  --time_list_out, -to  是否导出时间（时间、昵称、UID、内容不得全为否）
  --name_list_out, -no  是否导出昵称（时间、昵称、UID、内容不得全为否）
  --uid_list_out, -uo   是否导出UID（时间、昵称、UID、内容不得全为否）
  --cont_list_out, -co  是否导出内容（时间、昵称、UID、内容不得全为否）
  --cont_nil_out, -cno  是否过滤无意义内容（仅在导出内容时候起作用）
  --time_row_text TIME_ROW_TEXT, -tt TIME_ROW_TEXT
                        时间列表头的标题
  --name_row_text NAME_ROW_TEXT, -nt NAME_ROW_TEXT
                        昵称列表头的标题
  --uid_row_text UID_ROW_TEXT, -ut UID_ROW_TEXT
                        UID列表头的标题
  --cont_row_text CONT_ROW_TEXT, -ct CONT_ROW_TEXT
                        内容列表头的标题
  --multi_sheet_export MULTI_SHEET_EXPORT, -ms MULTI_SHEET_EXPORT
                        多工作表导出模式（0：非多工作表导出, 1：按消息对象导出, 2：按消息分组导出）
  --out_type OUT_TYPE, -ot OUT_TYPE
                        导出模式（0为按好友导出，非0按消息分组导出）
  --export_format EXPORT_FORMAT, -ef EXPORT_FORMAT
                        导出格式，支持xlsx，csv。（留空则默认xlsx）
```