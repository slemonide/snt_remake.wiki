Rays

'''
    if CONFIG.MAP_NUM_RAYS ~= 0 then
        for i=-CONFIG.MAP_NUM_RAYS,CONFIG.MAP_NUM_RAYS do
            local rot = self.game.player.rot + i * CONFIG.FOV/(2*CONFIG.MAP_NUM_RAYS)

            dist, side, points = self.game:getDistanceToObstacle(rot)

            if dist then
                line_points = {}

                table.insert(line_points, self.game.player.x)
                table.insert(line_points, self.game.player.y)

                for _, point in ipairs(points) do
                    table.insert(line_points, point.x)
                    table.insert(line_points, point.y)
                end


                love.graphics.setColor(0, 1, 0)
                love.graphics.line(line_points)

                for _, point in ipairs(points) do
                    love.graphics.setColor(1,0,0)
                    love.graphics.circle("fill", point.x, point.y, 0.1)
                end
            end
        end
    end
'''