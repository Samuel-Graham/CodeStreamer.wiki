Welcome to the fbbday wiki!


Stream
--
id INT UNSIGNED PRIMARY KEY
title  VARCHAR(255) NOT NULL
content blob

UserStream
--
user_id INT UNSIGNED FOREIGN
stream_id INT UNSIGNED FOREIGN
incharge_yn ENUM ('Y', 'N')

User
--
id INT UNSIGNED PRIMARY KEY
facebook_id VARCHAR(50) NOT NULL