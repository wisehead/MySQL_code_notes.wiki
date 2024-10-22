Welcome to the MySQL_code_notes wiki!

[[1.表空间管理]]

https://github.com/wisehead/MySQL_code_notes/wiki/1.TableSpace-Management

# 1.start from innodb
Basic Page
Tablespace的每一个文件都顺序的被分割成UNIV_PAGE_SIZE（16K）大小的单元，称为Basic Page
Basic Page有着统一的Layout：Header（38B） / Body / Tailer（8B），在Header中存在类型域（FIL_PAGE_TYPE），其实Body存储内容及其相应的Layout由不同的类型决定


## Page Header
* FIL_PAGE_SPACE_OR_CHKSUM：在 MySQL 4.0.14 之后是 Checksum
* FIL_PAGE_OFFSET："page no"，是 Page 在文件中的逻辑偏移量（0，1，2 ...）
* FIL_PAGE_PREV / FIL_PAGE_NEXT：所有 Page 构成双向链表
* FIL_PAGE_LSN：最新的修改该页的 mtr end lsn
* FIL_PAGE_TYPE：页的类型；常用的包括
    * Index Page：FIL_PAGE_INDEX 
    * Log Page：FIL_PAGE_UNDO_LOG
    * Descripter Page：FIL_PAGE_INODE / FIL_PAGE_IBUF_BITMAP / FIL_PAGE_TYPE_SYS / FIL_PAGE_TYPE_FSP_HDR
* FIL_PAGE_FILE_FLUSH_LSN：仅定义在系统表空间的第一个页，是判断 InnoDB 是否需要 Crash Recovery 的条件之一（另一个是 recv_sys->scanned_lsn > recv_sys→checkpoint）
* FIL_PAGE_SPACE_ID：Page 所归属的 tablespace id

## Page Trailer
* FIL_PAGE_END_LSN_OLD_CHKSUM：前四个字节表示Checksum，后四个字节表示FIL_PAGE_LSN的后四个字节

<img width="1347" alt="image" src="https://github.com/user-attachments/assets/a307cf43-8064-4a95-ad68-c8e9abdf9ce5">
