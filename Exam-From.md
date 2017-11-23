Ramdom Question

----
CREATE PROC sp_RandomQuestion
@MAMH nchar(5), @TRINHDO nchar(1), @MAGV nchar(8), @SOCAUTHI int
AS
BEGIN
	set rowcount @SOCAUTHI
	SELECT * FROM DBO.BODE WHERE MAMH = @MAMH and TRINHDO >= @TRINHDO and MAGV = @MAGV ORDER BY NEWID()
END
----