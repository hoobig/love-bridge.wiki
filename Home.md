avcg 
USE [TRAINING_201809]
GO
/****** Object:  UserDefinedFunction [dbo].[parseCSV]    Script Date: 9/19/2018 11:00:58 AM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

 
ALTER FUNCTION [dbo].[parseCSV] (@csv_str NVARCHAR(MAX),@delimiter varchar(50) )
 RETURNS @splittable TABLE (id int identity(1,1), csvvalues NVARCHAR(MAX), id_duplicate int)
AS
BEGIN  
 
    DECLARE @pointer    int,
            @temp       NVARCHAR(MAX)    
 
-- Check for NULL string or empty sting
    IF  (LEN(@csv_str) < 1 OR @csv_str IS NULL)
    BEGIN
        RETURN
    END
 
-- Loop through the string
    WHILE (LEN(@csv_str) > 0)
    BEGIN
        SELECT  @pointer = CHARINDEX(@delimiter,@csv_str)
        
        --IF @pointer > 0 then we found the delimiter in the string
        IF (@pointer > 0)
        BEGIN
            SET @temp = LEFT(@csv_str,@pointer-1)
            IF NOT EXISTS (SELECT id FROM @splittable WHERE csvvalues = @temp)
            BEGIN
                INSERT  INTO @splittable(csvvalues, id_duplicate)
                SELECT  @temp
                ,       0
            END
            ELSE 
            BEGIN
                INSERT  INTO @splittable(csvvalues, id_duplicate)
                SELECT  @temp
                ,       (SELECT top 1 id FROM @splittable WHERE csvvalues = @temp)
            END
 
            SET @csv_str = RIGHT(@csv_str,LEN(@csv_str) - @pointer - LEN(@delimiter) + 1)
        END
        ELSE -- Didnot find the delimiter. Hence full string is one value. Insert it into output table
        BEGIN
            INSERT  INTO @splittable(csvvalues,id_duplicate)
            SELECT  @csv_str
                ,   0
 
            SET     @csv_str = ''
        END
    END
    RETURN
END
 







