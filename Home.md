# My Own Shell

This is the simple imitation of bash.

## Table of Contents
- [My Own Shell](#my-own-shell)
	- [Table of Contents](#table-of-contents)
	- [シェルとは？](#シェルとは)
	- [処理の流れ](#処理の流れ)
	- [myshの構文木](#myshの構文木)
		- [lexer](#lexer)
		- [parser](#parser)
		- [Executer](#executer)
	- [SimpleCoomand](#simplecoomand)
	- [PipeLine](#pipeline)
	- [Redirect](#redirect)
	- [Prototype](#prototype)
		- [get_input](#get_input)
		- [lexer](#lexer-1)
		- [parser](#parser-1)
		- [executer](#executer-1)

## シェルとは？
シェルはOSのユーザーインターフェース。
シェルはユーザーが制御端末に入力したコマンドの読み込み、OSに実行を依頼し、OSの命令結果を表示する。

## 処理の流れ
字句解析器(lexerまたはtokenizer)：ユーザーが制御端末に入力したコマンド列を単語（token）ごとに分解します。  
構文解析(Parser):単語を文法規則に基づいた構文木に展開します。  
実行(Executer):構文木をもとに、シェルのもつリダイレクト・パイプと行った機能と合わせて実行します。  

```mermaid
flowchart LR
A[Lexer]-->B[Parser]-->C[Executer]--端末への文字入力-->A
```

### lexer
空白を取り除き単語ごとの線形リストを作成します。  
```c
typedef struct s_token{
	e_token_type	type;
	char		*value;
	struct s_token	*next;
}	t_token;
```
####単語の分類
|     |     |
| :-- | :-- |
| DLESS | << |
|DGREAT|>>|
|DGREATAND|>>&|
|ANDGREAT|&>|
|LESSAND|<&|
|GREATAND|>&|
|LESS|<|
|GREAT|>|
|ASSIGNMENT_WORD|=|
|NEWLINE|\n|
|PIPE|&#124;|
|IO_NUMBER_TOKEN|リダイレクト記号を右隣に持つ数字|
|WORD_TOKEN| 上記以外|

```mermaid
sequenceDiagram
    participant lexer
    participant init_lexer
    participant set_lexer_state
    participant skip_whitespace
    participant get_word_len_and_token_type
    participant get_token_type
    participant change_word_to_token
    lexer->>init_lexer: コマンド文字列、変数lexer
    init_lexer->>lexer: lexerにトークン種別テーブル等セット
    loop 着目文字種がコマンド文字列終端に至るまで
    lexer->>set_lexer_state: 変数lexer
    set_lexer_state->>lexer: 着目文字の文字種設定
    lexer->>skip_whitespace: 変数lexer
    skip_whitespace->>lexer: 文字種が空白の場合スキップ
    lexer->>get_word_len_and_token_type: 変数lexer
    get_word_len_and_token_type->>get_token_type: 変数lexer
    get_token_type->>get_word_len_and_token_type: トークン種別判定
    get_word_len_and_token_type->>get_word_len_and_token_type: トークン文字数取得
    get_word_len_and_token_type->>lexer: ;
    lexer->>change_word_to_token: 変数lexer
    change_word_to_token->>lexer: トークン種別と値をセットした変数tokenを返却
    end
```

### parser

Parser
再帰下降分析によりトークンリストをシェル文法で解釈可能か解析し、  
文法として正しい場合、コマンドのリストを作成する。  
コマンドリストは、以下の要素からなる（構成は下記図）
- （頂点）SIMPLECOMMANDまたはPIPELINE  
- CMD_PREFIX（入出力制御の部）  
- CMD_WORD（命令の部）  
- CMD_SUFFIX（入出力制御・コマンド引数の部）を持つように構成される。  

KeyWord  
- BNF記法：  
コンピューター言語などの文法の構造を表現する方法。  
非終端記号と終端記号で構成される。単語列を左辺を右辺に置き換えることを終端まで繰り返すことができれば、  
単語の列は文法のルールに適合していると判定できる。  
また、左辺を右辺に重複して記載することで再帰的な定義を行うことができる。  
- 再帰下降分析：  
入力された未知の字句が、BNFで表現される置き換え・再帰の関係のルールに従っているか解析する。  
実装では、BNFの左辺の記号に対応する関数が、右辺の関数を呼び出す（下降）、右辺の関数が左辺の関数を呼び出す（再帰）ように構成する。  

下記はPOSIXのShellgrammerより一部抜粋したBNF。「|」はORを表す。　  
処理を逐次言葉にすると、  
prefixはredirectに展開。  
redirectはio_file単体またはIO_NUMBER＋io_fileに展開。  
io_fileは各種リダイレクタとfilenameに展開、filenameは最終的にWORDに展開される。  
さらにprefixは再帰的な定義されており、リダイレクト処理を更に続けて記述することは許容されている。  
```
cmd_prefix       : io_redirect
                 | cmd_prefix io_redirect
io_redirect      : io_file
                 | IO_NUMBER io_file
io_file　　　　　　　　　　　　　　　　　　　　: '<'       filename
                 | LESSAND   filename
                 | '>'       filename
                 | GREATAND  filename
                 | DGREAT    filename
                 | LESSGREAT filename
filename         : WORD
```
#### parser_return_val
```mermaid
flowchart TD
A[SIMPLE_CMD or PIPELINE] --> |child|B[CMD_PREFIX]
B --> |sibling|C[CMD_WORD]
C --> |sibling|D[CMD_SUFFIX]
B --> |child|E[IO_REDIRECT]
D --> |child|G[IO_REDIRECT or WORD]
E --> |child|J[2nd IO_REDIRECT and so forth]
G --> |child|K[2nd IO_REDIRECT or WORD and so forth]
A --> |sibling|L[PIPELINE and so forth]
```
parserの処理の流れ
```mermaid
sequenceDiagram
    participant parser
    participant pipeline
    participant simple_command
    participant cmd_suf(pre)fix
    participant cmd_word
    participant io_redirect
    participant io_number
    participant io_file(io_here)
    participant filename(hereend)
parser->>pipeline:token
pipeline->>simple_command: token
simple_command->>cmd_suf(pre)fix: token
cmd_suf(pre)fix->>io_redirect: token
io_redirect->>io_number: token
io_number->>io_file(io_here) : token
io_file(io_here)->>filename(hereend) : token
filename(hereend)->>io_file(io_here) : cmdlst
io_file(io_here)->>io_number : cmdlst
io_number->>io_redirect : cmdlst
io_redirect->>cmd_suf(pre)fix : cmdlst
cmd_suf(pre)fix->>simple_command : cmdlst
simple_command->>cmd_word : token
cmd_word->>simple_command : cmdlst
simple_command->>pipeline : cmdlst
pipeline->>parser : cmdlst
```

### Executer
構文木の頂点ノードの種別に応じてコマンドの実行方法を判別します。
```mermaid
flowchart TD
A[executer] --> B{is simple_command ?}
B --yes--> C[simple_command]
B --no--> D[pipeline]
```

#### SimpleCoomand
パイプラインを持たない場合は、forkで子プロセスを作成し、子プロセスでリダイレクト処理（後述）を実行してexecveします。
```mermaid
sequenceDiagram
participant simple_command;
participant exec_simple_command;
participant my_execve;
participant exec_redirect;
participant get_path;
participant get_argv;
simple_command->>exec_simple_command: cmdlst;
exec_simple_command->>my_execve: cmdlst;
my_execve->>exec_redirect: cmdlst;
my_execve->>get_path: cmdlst;
get_path->>my_execve: path of external command bynary;
my_execve->>get_argv: cmdlst;
get_argv->>my_execve: commandline argv;
```

## PipeLine
```mermaid
sequenceDiagram
    participant exec_pipe 
    participant get_pipe_count 
    participant make_pipe_recursive
    participant exec_pipe_execve
exec_pipe ->> get_pipe_count: cmdlst
get_pipe_count ->> exec_pipe : total of pipe
exec_pipe ->> make_pipe_recursive : cmdlst, total of pipe
make_pipe_recursive ->> make_pipe_recursive: 
note over make_pipe_recursive: connect child -> parent
make_pipe_recursive ->> exec_pipe_execve: execve from child process
```

## Redirect
```mermaid
sequenceDiagram
participant exec_redirect
participant get_node_iterate
participant get_node_value
participant redirect_out
participant redirect_out_fd
participant redirect_in
participant redirect_in_fd
exec_redirect->>get_node_iterate : cmdlst(top of lst)
get_node_iterate->>exec_redirect : cmdlst(io_redirect)
exec_redirect->>get_node_value : cmdlst(io_redirect)
get_node_value->>exec_redirect : value of io_redirect
exec_redirect->>redirect_out : close stdout, connect file
exec_redirect->>redirect_out_fd : close stdout, connecct fd
exec_redirect->>redirect_in : close stdin, connect file
exec_redirect->>redirect_in_fd : close stdin, connect fd
```

## Prototype
### get_input
標準入力から受け取ったコマンドライン文字列を返します。
```
  char*		get_input(void)
```
| I/O       | Type      | Description                |
| :-------- | :-------  | :------------------------- |
| `pram`    | `none`  | 必須                          |
| `return`  | `char*`    | error時にはNULLを返却 |

### lexer
コマンド行を受け取り、トークンリストを返す。
```
  t_token*		lexer(char *src)
```
| I/O       | Type      | Description                |
| :-------- | :-------  | :------------------------- |
| `pram`    | `char*`  | 必須                          |
| `return`  | `t_token*`    | error時にはNULLを返却 |

### parser
トークン列を受け取り、シェル文法に基づいて作成した構文木リストを返す。
```
  t_cmd*		parser(char *src)
```
| I/O       | Type      | Description                |
| :-------- | :-------  | :------------------------- |
| `pram`    | `char*`  | 必須                          |
| `return`  | `t_cmd*`    | error時にはNULLを返却 |

### executer
構文木リストを受け取りコマンドを実行。
```
  void		executer(t_cmdlst *cmdlst)
```
| I/O       | Type      | Description                |
| :-------- | :-------  | :------------------------- |
| `pram`    | `t_cmdlst`  | 必須                          |
| `return`  | `none`    | なし |
