# NAME

mess822 - parse a mail message header in RFC 822 format

# SYNTAX

**\#include \<mess822.h\>**

int **mess822_begin**(&*h*,*a*);  
int **mess822_line**(&*h*,&*line*);  
int **mess822_end**(&*h*);

int **mess822_ok**(&*line*);

stralloc *line*;  
mess822_action *a*\[\];  
mess822_header *h* = MESS822_HEADER;

# DESCRIPTION

To be filled in.

# SEE ALSO
[mess822_addr(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_addr.3),
[mess822_date(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_date.3),
[mess822_fold(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_fold.3),
[mess822_quote(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_quote.3),
[mess822_token(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_token.3),
[mess822_when(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_when.3),
