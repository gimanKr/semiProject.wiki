
DROP TABLE Exboard_IMG;
DROP TABLE Exboard_COMMENT;
DROP TABLE Exboard;
DROP TABLE EXFEED_IMG;
DROP TABLE EXFEED_LIKE;
DROP TABLE EXFEED_comment;
DROP TABLE EXFEED;
DROP TABLE follow;
DROP TABLE EXCHART;
DROP TABLE MEMBER;

drop sequence SEQ_USERNO;
drop sequence SEQ_followNO;
drop sequence SEQ_EXCHARTNO;
drop sequence SEQ_EXFEEDNO;
drop sequence SEQ_EXFEEDcommentNO;
drop sequence SEQ_EXFEEDLIKENO;
drop SEQUENCE SEQ_EXFEEDIMGNO;
drop sequence SEQ_Exboardno;
drop sequence SEQ_ExboardCOMENTno;
drop sequence SEQ_ExboardIMGno;





-------------------------------------USER테이블-----------------------------------------
CREATE TABLE MEMBER (
	user_no	NUMBER	NOT NULL,
	user_Id	VARCHAR2(30)	NOT NULL,
	user_pwd	VARCHAR2(30)	NOT NULL,
	user_name	VARCHAR2(30)	NOT NULL,
	user_adress	VARCHAR2(50)	NULL,
	proflie_img	VARCHAR2(200)	NULL,	
	enroll_date	DATE DEFAULT sysdate NOT NULL,	
	delete_check	VARCHAR2(20) DEFAULT 'N' not null,	
	status_msg	VARCHAR2(200)	NULL
);

ALTER TABLE MEMBER ADD CONSTRAINT PK_USER PRIMARY KEY (
	user_no
);
create SEQUENCE SEQ_USERNO;


CREATE TABLE follow (
	follow_no	NUMBER	NOT NULL,
	following_user	NUMBER	NOT NULL,	
    follower_user	NUMBER	NOT NULL,	
	status	VARCHAR2(10)	NOT NULL
);

ALTER TABLE follow ADD CONSTRAINT PK_FOLLOW PRIMARY KEY (
	follow_no
);

ALTER TABLE follow ADD CONSTRAINT FK_user_TO_follow_1 FOREIGN KEY (
	following_user
)
REFERENCES MEMBER (
	user_no
);

ALTER TABLE follow ADD CONSTRAINT FK_user_TO_follow_2 FOREIGN KEY (
	follower_user
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_followNO;

CREATE TABLE EXCHART (
	EXCHART_NO	number	NOT NULL,
	EXCHART_TIME	number	NOT NULL,
	EXCHART_TARGET	varchar(100) NOT NULL, -- 가슴 어깨 등 이두 삼두 하체로 구분,
    CHECK(EXCHART_TARGET IN('가슴','어깨','등','이두','삼두','하체')),
	EXCHART_DAY	date	DEFAULT sysdate NOT NULL,	
	USER_NO	NUMBER	NOT NULL	--어떤 유저가 해당운동을 했는지 확인하기 위한 외래키
);

ALTER TABLE EXCHART ADD CONSTRAINT PK_EXCHART PRIMARY KEY (
	EXCHART_NO
);

ALTER TABLE EXCHART ADD CONSTRAINT FK_user_TO_EXCHART FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_EXCHARTNO;


-----------------------------------------------------운동피드관련 테이블 ---------------------------------------------
CREATE TABLE EXFEED (
	EXFEED_NO NUMBER	NOT NULL,	
	user_no	NUMBER	NOT NULL, --어떤 사람이 피드를 올렸는지 확인하기 위한 유저외래키
	EXFEED_TEXT	VARCHAR2(100)	NULL,--피드 글
	update_date	DATE DEFAULT sysdate NOT NULL	,
	delete_date	DATE DEFAULT null --만약 삭제버튼이 클릭되면 sysdate,
);

ALTER TABLE EXFEED ADD CONSTRAINT PK_EXFEED PRIMARY KEY (
	EXFEED_NO
);


ALTER TABLE EXFEED ADD CONSTRAINT FK_user_TO_EXFEED FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_EXFEEDNO;


CREATE TABLE EXFEED_comment (
	comment_no	NUMBER	NOT NULL,	
	comment_TEXT	VARCHAR2(200)	NOT NULL,	
	EXFEED_NO	NUMBER	NOT NULL, --해당 댓글이 어느 피드에 댓글인지 확인할 EXFEED_NO외래키
	user_no	NUMBER	NOT NULL	--어떤 유저가 댓글을 남겨는진 확인할 USER의 외래키
);


ALTER TABLE EXFEED_comment ADD CONSTRAINT PK_EXFEEDcomment PRIMARY KEY (
	comment_no
);


ALTER TABLE EXFEED_comment ADD CONSTRAINT FK_EXFEED_TO_EXFEED_comment FOREIGN KEY (
	EXFEED_NO	
)
REFERENCES EXFEED (
	EXFEED_NO	
);

ALTER TABLE EXFEED_comment ADD CONSTRAINT FK_user_TO_EXFEED_comment FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_EXFEEDcommentNO;

CREATE TABLE EXFEED_LIKE (
	like_no	NUMBER	NOT NULL,
    EXFEED_NO	NUMBER	NOT NULL,
    user_no	NUMBER	NOT NULL	
);


ALTER TABLE EXFEED_LIKE ADD CONSTRAINT PK_LIKE PRIMARY KEY (
	like_no
);


ALTER TABLE EXFEED_LIKE ADD CONSTRAINT FK_EXFEED_TO_EXFEED_LIKE FOREIGN KEY (
	EXFEED_NO
)
REFERENCES EXFEED (
	EXFEED_NO
);

ALTER TABLE EXFEED_LIKE ADD CONSTRAINT FK_user_TO_EXFEED_LIKE FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);




create SEQUENCE SEQ_EXFEEDLIKENO;


CREATE TABLE EXFEED_IMG (
    EXFEEDIMG_NO NUMBER	NOT NULL,
	EXFEED_NO	NUMBER	NOT NULL, -- 어떤 피드의 사진인지 확인하기 위해서
	EXFEED_url	VARCHAR2(100)	NOT NULL, 
	ORIGIN_NAME	VARCHAR2(100)	NULL,
	CHANGE_NAME	VARCHAR2(100)	NULL,
	DELETE_IMG	DATE DEFAULT NULL  NOT NULL	--만약 삭제 버튼이 클릭된다면 SYSDATE
);

ALTER TABLE EXFEED_IMG ADD CONSTRAINT PK_EXFEED_IMG PRIMARY KEY (
	EXFEEDIMG_NO
);

ALTER TABLE EXFEED_IMG ADD CONSTRAINT FK_EXFEED_TO_EXFEED_IMG FOREIGN KEY (
	EXFEED_NO
)
REFERENCES EXFEED (
	EXFEED_NO
);

create SEQUENCE SEQ_EXFEEDIMGNO;


--------------------------------------------------자유게시판 관련 테이블-----------------------------------------
CREATE TABLE Exboard(
    Exboard_no NUMBER	NOT NULL,
	user_no	NUMBER	NOT NULL,	--어떤 유저가 게시글을 작성했는지 알기위한 USER외래키
	Exboard_title	VARCHAR2(100)	NOT NULL,
	Exboard_text	VARCHAR2(500)	NOT NULL,
	Exboard_category	VARCHAR2(50)	NOT NULL,
	update_date	DATE	NOT NULL,
	delete_Date	DATE	DEFAULT null NULL,
	BOARD_COUNT	NUMBER DEFAULT 0	NOT NULL  
);

ALTER TABLE Exboard ADD CONSTRAINT PK_Exboard PRIMARY KEY (
	Exboard_no
);

ALTER TABLE Exboard ADD CONSTRAINT FK_user_TO_Exboard FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_Exboardno;


CREATE TABLE Exboard_COMMENT (
	Exboard_COMMENT_no	number	NOT NULL,
	Exboard_COMMENT_TEXY	VARCHAR2(200)	NOT NULL,
	Exboard_no	NUMBER	NOT NULL, --어느 게시물의 게시글인지 확인하기 위한 외래키
	user_no	NUMBER	NOT NULL --누가 댓글을 달았는지 확인하는 외래키
);

ALTER TABLE Exboard_COMMENT ADD CONSTRAINT PK_Exboard_COMMENT PRIMARY KEY (
	Exboard_COMMENT_no
);

ALTER TABLE Exboard_COMMENT ADD CONSTRAINT FK_Exboard_TO_Exboard_COMMENT FOREIGN KEY (
	 Exboard_no
)
REFERENCES Exboard (
	 Exboard_no
);

ALTER TABLE Exboard_COMMENT ADD CONSTRAINT FK_user_TO_Exboard_COMMENT FOREIGN KEY (
	user_no
)
REFERENCES MEMBER (
	user_no
);

create SEQUENCE SEQ_ExboardCOMENTno;

CREATE TABLE Exboard_IMG (
	Exboard_IMG_no	NUMBER	NOT NULL,
	Exboard_no	NUMBER	NOT NULL, --어떤 게시글의 사진이진 확인하는 외래키
	Exboard_IMG	VARCHAR2(100)	NOT NULL,
	ORIGIN_NAME	VARCHAR2(100)	NULL,
	CHANGE_NAME	VARCHAR2(100)	NULL,
	DELETE_IMG	DATE	DEFAULT NULL  NULL	-- '만약 삭제버튼이 클릭되면 sysdate'
);

ALTER TABLE Exboard_IMG ADD CONSTRAINT PK_Exboard_IMG PRIMARY KEY (
	Exboard_IMG_no
);


ALTER TABLE Exboard_IMG ADD CONSTRAINT FK_Exboard_TO_Exboard_IMG FOREIGN KEY (
	Exboard_no
)
REFERENCES Exboard (
	Exboard_no
);

create SEQUENCE SEQ_ExboardIMGno;


















