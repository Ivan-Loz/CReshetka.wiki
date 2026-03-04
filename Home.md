
public static void ClearAllData()
        {
            using (var conn = new SqlConnection(connString))
            using (var cmd = new SqlCommand())
            {
                cmd.Connection = conn;
                conn.Open();

                cmd.CommandText = @"
        TRUNCATE TABLE TrackerData;
        TRUNCATE TABLE Users;";

                cmd.ExecuteNonQuery();
            }
            Console.WriteLine("База полностью очищена");
        }